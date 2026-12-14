# Payment Processing System — System Design

> Interview-preparation design for an e-commerce payment platform. This document consolidates the original hand-drawn design and the discussion around hosted checkout, redirects, webhooks, idempotency, consistency, availability, and scaling.
>
> **Scope note:** This is a logical system design, not a production-ready payment implementation. Gateway capabilities, payment state transitions, retry rules, and compliance requirements must be validated against the chosen provider.

## 1. Problem Statement

Design a highly available and scalable payment processing system that allows an authenticated customer to pay for an order using an external payment gateway. The system must prevent duplicate charges, track payment outcomes reliably, notify the customer/order system, and recover from failures such as timeouts, duplicate webhooks, and service crashes.

Example: a customer places an order worth ₹1,500 and pays through a hosted checkout page provided by a payment gateway.

## 2. Requirements

### 2.1 Functional Requirements

1. An authenticated customer can initiate payment for an order.
2. The system validates that the order belongs to the authenticated customer and is payable.
3. The system derives the payable amount from trusted order data; it does not trust an amount supplied by the browser.
4. The system creates a payment attempt and initiates a checkout session with an external payment gateway.
5. The customer is redirected to the gateway-hosted checkout page to enter card/UPI/payment details.
6. The gateway can redirect the customer back to the merchant's return URL after checkout.
7. The gateway can asynchronously notify the backend of payment outcomes using a webhook.
8. The customer can query payment status.
9. The system updates the associated order when payment is confirmed.
10. The system can issue a receipt for a successful payment.
11. The system supports retries after a payment is definitively failed or safely resolved.
12. The system supports reconciliation for payments whose final status is unknown or whose webhook was missed.

### 2.2 Non-Functional Requirements

- **Correctness and consistency:** payment and order state must be updated safely; a payment must not be treated as successful based only on a browser redirect.
- **Idempotency:** retries and duplicate requests must not cause duplicate charges.
- **Availability:** payment initiation and status lookup should remain highly available, subject to gateway availability.
- **Durability:** payment attempts, gateway references, webhook events, and state transitions must be persisted.
- **Scalability:** support high traffic and seasonal peaks through horizontal scaling and backpressure.
- **Security:** authenticate users, authorize order access, use HTTPS/TLS, verify gateway webhook signatures, and minimize exposure to cardholder data.
- **Observability:** trace requests and payment attempts; monitor pending payments, gateway errors, webhook lag, and reconciliation outcomes.

### 2.3 Scale Assumption

The initial discussion used **100 million payment requests per day** as a peak-season planning assumption.

Average request rate:

\[
100,000,000 \/ 86,400 \\approx 1,157 \\text{ requests/second}
\]

This is an average, not a peak capacity target. Capacity planning must account for traffic bursts, request mix, gateway latency, database throughput, retries, and provider rate limits. The earlier estimate of 500 concurrent requests per application instance is only a hypothesis; validate it with load tests and realistic latency distributions.

## 3. Core Domain Entities

The initial sketch included Product, Order, Transaction, and Receipt. The design discussion introduced a distinct **Payment** entity because an order can have multiple payment attempts.

### 3.1 Product

Represents an item available for purchase.

| Field | Description |
|---|---|
| `productId` | Unique product identifier |
| `cost` | Current/list price; final order price should be snapshotted on the order |
| `type` | Product type |
| `category` | Product category |
| `reviewRating` | Product rating; not required by payment processing itself |

### 3.2 Order

Represents the customer's purchase intent.

| Field | Description |
|---|---|
| `orderId` | Unique order identifier |
| `userId` | Owner/customer identifier |
| `productId` | Purchased product or reference to order items |
| `amount` | Final payable amount, stored in a trusted server-side record |
| `currency` | Currency, e.g. INR |
| `status` | e.g. `CREATED`, `PAYMENT_PENDING`, `PAID`, `PAYMENT_FAILED`, `CANCELLED` |
| `createdAt`, `updatedAt` | Audit timestamps |

For a real multi-item cart, use an `OrderItem` collection/table rather than a single `productId`.

### 3.3 Payment

Represents one attempt to pay for an order. An order can have multiple payment attempts, for example after a confirmed failure.

| Field | Description |
|---|---|
| `paymentId` | Internal unique payment-attempt ID |
| `orderId` | Associated order |
| `userId` | Customer who owns the payment |
| `amount`, `currency` | Immutable amount/currency for this attempt |
| `status` | `CREATED`, `PROCESSING`, `SUCCEEDED`, `FAILED`, `UNKNOWN` or equivalent |
| `idempotencyKey` | Client request key, scoped to the customer/merchant |
| `gatewaySessionId` | Gateway checkout/session reference |
| `gatewayTransactionId` | Gateway transaction reference, once known |
| `createdAt`, `updatedAt` | Audit timestamps |

Suggested constraints and indexes:
- Unique `(merchantId, userId, idempotencyKey)` or an equivalent appropriately scoped key.
- Index `(orderId, createdAt)`.
- Enforce at most one unresolved/active payment attempt per order using a transaction, lock, conditional update, or database-specific constraint.
- Do not assume a unique idempotency key alone prevents two different keys from creating concurrent attempts for the same order.

### 3.4 Transaction

Represents the external gateway's transaction/result details. Depending on the provider and implementation, some of these fields may be stored on Payment instead of a separate table.

| Field | Description |
|---|---|
| `transactionId` | Internal or gateway transaction identifier |
| `paymentId` | Associated internal payment attempt |
| `gatewayTransactionId` | Provider's transaction reference |
| `status` | Gateway-reported status |
| `amount`, `currency` | Amount/currency reported by gateway |
| `createdAt`, `updatedAt` | Audit timestamps |

### 3.5 Receipt

Represents proof/record of a successful payment.

| Field | Description |
|---|---|
| `receiptId` | Unique receipt identifier |
| `orderId` | Associated order |
| `paymentId` | Successful payment attempt |
| `amount`, `currency` | Paid amount and currency |
| `issuedAt` | Receipt creation time |

## 4. API Design

All customer-facing endpoints require authentication. The authenticated user identity comes from the validated JWT/session, not from a caller-supplied `userId`.

### 4.1 Initiate Payment

`POST /payments`

Headers:

```http
Authorization: Bearer <JWT>
Idempotency-Key: <unique-key-for-this-logical-attempt>
Content-Type: application/json
```

Request:

```json
{
  "orderId": "ORD123"
}
```

The backend:
1. Authenticates the user.
2. Loads the order and verifies ownership and payable state.
3. Derives amount/currency from trusted order data.
4. Checks the idempotency key and any active payment attempt for the order.
5. Atomically creates or retrieves the payment attempt.
6. Creates a checkout session with the gateway.
7. Persists the gateway session reference and returns a checkout URL.

Example response:

```json
{
  "paymentId": "PAY001",
  "orderId": "ORD123",
  "status": "PROCESSING",
  "checkoutUrl": "https://gateway.example/checkout/session-123"
}
```

The response may use a more specific status such as `CHECKOUT_READY`. The exact state vocabulary should be standardized across the implementation.

### 4.2 Get Payment Status

`GET /payments/{paymentId}`

Headers:

```http
Authorization: Bearer <JWT>
```

The backend verifies that the payment belongs to the authenticated user and returns the latest known state.

Example:

```json
{
  "paymentId": "PAY001",
  "orderId": "ORD123",
  "status": "PROCESSING"
}
```

The frontend can poll this endpoint with bounded backoff, or use Server-Sent Events/WebSockets if real-time updates are required. The browser return URL itself is not proof of payment success.

### 4.3 Gateway Webhook

`POST /webhooks/payment-gateway`

This is a server-to-server endpoint called by the gateway. It does not use the customer's JWT as its authentication mechanism.

The handler should:
1. Verify the provider's webhook signature using the provider's documented scheme.
2. Validate event identity, payment/session reference, amount, currency, and merchant/account.
3. Deduplicate webhook deliveries using the provider event ID or another stable event identifier.
4. Persist the event durably.
5. Apply a valid state transition idempotently.
6. Publish/record downstream work to update the order and notify the customer.
7. Return the provider-required acknowledgement promptly after durable acceptance.

Example payload (illustrative only):

```json
{
  "eventId": "EVT789",
  "gatewaySessionId": "GS123",
  "gatewayTransactionId": "GTX456",
  "status": "SUCCESS",
  "amount": 1500,
  "currency": "INR"
}
```

### 4.4 Gateway Status Lookup

The Payment Processor may call the gateway's server-side status API when a payment remains unresolved. This is used for recovery/reconciliation, not as a browser-facing endpoint.

### 4.5 Internal Order Update / Event

After a payment is confirmed, the Payment Processor informs the Order Service, preferably through a durable event/outbox mechanism.

Example event:

```json
{
  "eventId": "PAYMENT_SUCCEEDED_PAY001",
  "eventType": "PaymentSucceeded",
  "paymentId": "PAY001",
  "orderId": "ORD123",
  "amount": 1500,
  "currency": "INR"
}
```

The Order Service must also process this event idempotently.

## 5. High-Level Architecture

```mermaid
flowchart LR
    U[Customer Browser / App] -->|HTTPS: POST /payments| AG[API Gateway]
    AG -->|JWT validation, routing, rate limits| LB[Load Balancer]
    LB --> PP[Payment Processor Instances]
    PP <--> DB[(Payment Database)]
    PP -->|Create checkout session| GW[External Payment Gateway]
    GW -->|Checkout URL| PP
    PP -->|paymentId + checkoutUrl| U
    U -->|Browser redirect| HC[Gateway Hosted Checkout]
    HC -->|Customer completes payment| GW
    GW -->|Browser return URL| U
    GW -->|Signed webhook| WH[Webhook Handler]
    WH --> DB
    WH --> Q[(Durable Queue / Event Bus)]
    Q --> OS[Order Service]
    OS --> ODB[(Order Database)]
    Q --> NS[Notification Service]
    NS --> U
    REC[Reconciliation Worker] --> DB
    REC -->|Query unresolved payment| GW
```

### Component Responsibilities

- **Client:** initiates payment, retains the idempotency key for the logical attempt, follows the returned checkout URL, and queries payment status.
- **API Gateway:** TLS termination, JWT validation (or delegation to an identity layer), request validation, rate limiting, and routing. Ensure TLS is used on internal hops where required by the threat model.
- **Load Balancer:** distributes requests across healthy Payment Processor instances.
- **Payment Processor:** owns payment-attempt creation, order validation, idempotency, gateway integration, payment state, and status APIs.
- **Payment Database:** durable source of truth for payment attempts and gateway references.
- **Payment Gateway:** hosted checkout and payment execution.
- **Webhook Handler:** verifies and deduplicates gateway events, then applies state changes.
- **Queue/Event Bus:** decouples downstream order updates and notifications; buffers work during bursts.
- **Order Service:** updates order state based on confirmed payment events.
- **Notification Service:** sends customer-facing updates.
- **Reconciliation Worker:** resolves unknown/stuck payment attempts by querying the gateway and comparing records.

## 6. Hosted Checkout, Redirect, and Webhook Flow

Hosted checkout means card/payment details are entered on the gateway's page or in a provider-controlled checkout component. The merchant backend should avoid receiving raw card details when the provider's hosted/tokenized integration supports it.

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Browser
    participant API as API Gateway
    participant PP as Payment Processor
    participant DB as Payment DB
    participant GW as Payment Gateway
    participant WH as Webhook Handler
    participant Q as Event Bus
    participant OS as Order Service

    Customer->>Browser: Click Pay Now
    Note over Browser: Generate/reuse idempotency key for this logical attempt
    Browser->>API: POST /payments + JWT + Idempotency-Key
    API->>PP: Authenticated request
    PP->>DB: Validate order and create/retrieve payment attempt
    PP->>GW: Create checkout session using stable gateway idempotency reference
    GW-->>PP: gatewaySessionId + checkoutUrl
    PP->>DB: Persist gateway session reference
    PP-->>Browser: paymentId + checkoutUrl + PROCESSING/CHECKOUT_READY
    Browser->>GW: Redirect to hosted checkout
    Customer->>GW: Enter payment details and authorize
    GW-->>Browser: Redirect to merchant return URL
    GW->>WH: Signed payment webhook (may be delayed/retried/duplicated)
    WH->>DB: Verify, deduplicate, persist event and update payment
    WH->>Q: Publish PaymentSucceeded/PaymentFailed via durable outbox
    Q->>OS: Deliver payment event
    OS->>OS: Idempotently update order
    Browser->>API: GET /payments/{paymentId}
    API->>PP: Fetch latest known status
    PP->>DB: Read payment status
    PP-->>Browser: Current payment status
```

### Important distinction: Return URL vs Webhook

- **Return URL:** browser navigation for user experience. It can display a “processing” page and query the backend.
- **Webhook:** server-to-server notification used to update backend state. Verify it cryptographically and validate its contents.
- Never mark a payment successful solely because the browser landed on a success URL or supplied a success query parameter.
- Webhooks may be delayed, duplicated, or arrive out of order. The handler must be idempotent and enforce allowed state transitions.

## 7. Deep Dive: Idempotency and Duplicate-Charge Prevention

### 7.1 What is an Idempotency Key?

An idempotency key identifies one logical payment-creation request. Repeating the same request with the same key should return/recover the same payment attempt rather than create a new one.

For the proposed flow, the frontend generates a high-entropy UUID before the first `POST /payments` request and sends it in the `Idempotency-Key` header.

Example:

```http
POST /payments
Authorization: Bearer <JWT>
Idempotency-Key: 8f9d...unique-uuid
```

The key must be reused for retries of that same logical attempt. A new key represents a new attempt, for example after the previous attempt is definitively failed and a retry is allowed.

The frontend can retain the key/payment-attempt reference in application state and suitable session persistence. The backend should also expose a way to retrieve the current payment attempt for an order so that a reload or lost browser state does not force a blind new attempt.

### 7.2 Server-Side Enforcement

The backend must not trust the client to enforce uniqueness.

Recommended protections:
- Store the idempotency key with the payment attempt.
- Enforce a unique constraint on an appropriately scoped key, such as `(merchantId, userId, idempotencyKey)`.
- Store a request fingerprint (e.g. order ID and relevant immutable request attributes). If the same key is reused with a materially different request, reject it.
- Atomically create or retrieve the payment attempt.
- Independently enforce that an order cannot have multiple unresolved payment attempts. A different key must not bypass this rule.
- Validate order ownership and payable state on every request.

A check-then-insert in application code alone is unsafe under concurrency. Use a database unique constraint, transaction, row lock, or conditional state transition.

### 7.3 Gateway-Level Idempotency

There are two idempotency boundaries:

1. **Client → Payment Processor:** prevents duplicate internal payment-attempt creation.
2. **Payment Processor → Gateway:** prevents duplicate gateway-side payment creation/charge when the processor retries an uncertain gateway request.

When supported, send a stable gateway idempotency key derived from or associated with the internal `paymentId`. Reuse it for retries of the same gateway operation. Confirm the provider's exact semantics and retention window.

### 7.4 Failure Scenario: Gateway Charged, Processor Crashed

Scenario:
1. Payment Processor creates `PAY001` with `PROCESSING`.
2. It calls the gateway.
3. Gateway successfully charges the customer.
4. Payment Processor crashes before persisting the gateway response.
5. Customer retries with the same idempotency key.

Correct behavior:
- The retry finds `PAY001` and does not create a second internal payment attempt.
- The processor must not blindly issue a fresh gateway charge.
- It should recover using the stable gateway idempotency key, gateway session/merchant reference, webhook event, or gateway status API.
- Until resolved, keep the payment in an unresolved state such as `PROCESSING` or `UNKNOWN`.
- Reconciliation eventually determines the authoritative outcome.

A database record alone cannot reveal whether the external gateway charged the customer if the response was lost. The gateway must be queried or its webhook reconciled.

## 8. Deep Dive: Security — JWT, HTTPS, and Header Tampering

These mechanisms solve different problems:

| Mechanism | Responsibility |
|---|---|
| JWT/session authentication | Establishes the caller's identity and claims |
| Authorization checks | Confirms the user owns the order/payment |
| HTTPS/TLS | Protects request confidentiality and integrity in transit and authenticates the server |
| Idempotency key + database constraints | Prevents duplicate processing of the same logical request |
| Order-level active-attempt rule | Prevents a caller from bypassing protection by choosing a different key |
| Webhook signature verification | Authenticates gateway-originated webhook messages |

A JWT does not protect arbitrary HTTP headers. TLS prevents an on-path attacker from silently modifying an encrypted request without detection, assuming TLS is correctly configured and trusted endpoints are not compromised.

However, the user controls their own browser and can deliberately edit headers or issue a new HTTPS request. Therefore:
- Do not treat the idempotency key as authorization or proof of identity.
- Authenticate the user and verify order ownership.
- Enforce active-payment rules on the server/database.
- Reject reuse of the same key with a different request fingerprint.
- Rate-limit and audit suspicious attempts.

JWTs are typically signed, not encrypted. Their signature protects the token from undetected modification; it does not automatically protect other request headers.

## 9. Deep Dive: Payment State and Consistency

### 9.1 Suggested Payment State Model

A simple state model:

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PROCESSING
    PROCESSING --> SUCCEEDED
    PROCESSING --> FAILED
    PROCESSING --> UNKNOWN
    UNKNOWN --> PROCESSING
    UNKNOWN --> SUCCEEDED
    UNKNOWN --> FAILED
    SUCCEEDED --> [*]
    FAILED --> [*]
```

The exact transitions depend on gateway semantics. Terminal states should not be casually overwritten. For example, a late duplicate event should not move `SUCCEEDED` back to `PROCESSING`.

### 9.2 Payment and Order Are Separate State Machines

A payment attempt can fail while the order remains payable for another attempt. A successful payment should cause the order to transition to `PAID` (or the equivalent business state).

An order may have:
- `PAY001 = FAILED`
- `PAY002 = SUCCEEDED`

The order should be fulfilled only once, based on a confirmed successful payment and an idempotent order update.

### 9.3 Atomicity Across Services

A database transaction cannot normally atomically include an external gateway charge and a separate Order Service database update.

Do not claim global ACID atomicity across these boundaries. Instead:
- Use local database transactions for each service's state changes.
- Use idempotent gateway operations and webhook handling.
- Use a transactional outbox to atomically persist a payment state change and the event to publish.
- Make the Order Service consume events idempotently.
- Reconcile uncertain external outcomes.

This is an eventual-consistency workflow with explicit recovery, not one distributed database transaction.

## 10. Deep Dive: Webhook Reliability

Webhook handling must assume at-least-once delivery and possible reordering.

Recommended flow:
1. Verify signature using raw request bytes and the provider's documented method.
2. Validate merchant/account, gateway session/transaction reference, amount, currency, and event type.
3. Deduplicate by provider event ID (unique constraint).
4. Persist the webhook event before acknowledging it.
5. Apply a valid payment state transition.
6. Use a transactional outbox to publish downstream events.
7. Return the provider-required acknowledgement.
8. Retry internal processing safely if downstream work fails.

Do not trust a webhook merely because it contains a familiar `paymentId`. Validate it against the stored gateway session/transaction and expected amount/currency.

## 11. Deep Dive: Queue, Notifications, and Reconciliation

### 11.1 Where a Queue Helps

A queue/event bus is useful for:
- Order status updates.
- Customer notifications.
- Receipt generation.
- Analytics/audit pipelines.
- Webhook processing decoupled from downstream services.
- Buffering asynchronous work during traffic spikes.

A queue does not automatically make synchronous gateway checkout available. If payment initiation itself is queued, define the customer experience explicitly: return an accepted/pending response and let the client query status.

Use durable messages, bounded retries, dead-letter handling, and idempotent consumers. Consider the transactional outbox pattern to avoid committing a database update while losing the corresponding event.

### 11.2 Notifications

After a confirmed payment state transition:
- Publish a payment event.
- Update the order.
- Notify the customer (email/SMS/push/in-app as required).

Notifications are not the source of truth. The payment status API and durable database record are.

### 11.3 Reconciliation

A scheduled worker scans payments stuck in `PROCESSING`/`UNKNOWN` beyond a defined threshold.

It queries the gateway using a stored gateway reference or merchant reference, compares the provider result with local state, and safely updates the payment. It should also detect mismatches and route them to operational review.

## 12. Deep Dive: Scaling and Availability

### 12.1 Horizontal Scaling

- Run multiple stateless Payment Processor instances behind a load balancer.
- Keep payment state in a shared durable database, not in instance memory.
- Scale webhook consumers and notification workers independently.
- Use connection pooling and database capacity controls.
- Apply rate limits and circuit breakers around gateway calls.
- Use health checks and graceful deployment/draining.

### 12.2 Queue and Backpressure

The original scaling sketch proposed a queue to absorb unexpected traffic spikes and keep the system responsive. This is useful for asynchronous work. For synchronous checkout-session creation, define timeouts and return a clear pending/retryable response if the gateway is unavailable; do not silently queue a charge without communicating the state to the customer.

### 12.3 Capacity Planning

At 100 million requests/day, average rate is approximately 1,157 requests/second. Estimate peak-to-average ratio from actual business traffic and load-test:
- Payment API throughput and latency.
- Database writes, indexes, locks, and connection limits.
- Gateway request quotas and latency.
- Webhook volume and duplicate rate.
- Queue throughput and consumer lag.
- Reconciliation workload.

Do not size instances solely from a guessed “500 concurrent requests per instance” number. Measure realistic CPU, memory, thread/connection usage, and tail latency under load.

### 12.4 Availability and Failure Isolation

- Use multiple application instances and health-checked load balancing.
- Use database backups, replication, and tested recovery procedures.
- Set connection/read/write timeouts for gateway calls.
- Use circuit breakers and controlled retries with exponential backoff and jitter.
- Avoid retrying non-idempotent gateway operations without a stable gateway idempotency key or status check.
- Isolate notification failures from payment state updates.
- Monitor queue lag, webhook failures, unresolved payments, and gateway error rates.

## 13. Database Design Sketch

A simplified relational schema:

```sql
CREATE TABLE payment (
    payment_id              VARCHAR(64) PRIMARY KEY,
    order_id                VARCHAR(64) NOT NULL,
    user_id                 VARCHAR(64) NOT NULL,
    amount_minor            BIGINT NOT NULL,
    currency                CHAR(3) NOT NULL,
    status                  VARCHAR(32) NOT NULL,
    idempotency_key          VARCHAR(128) NOT NULL,
    request_fingerprint      VARCHAR(128) NOT NULL,
    gateway_session_id       VARCHAR(128),
    gateway_transaction_id   VARCHAR(128),
    created_at               TIMESTAMP NOT NULL,
    updated_at               TIMESTAMP NOT NULL,
    UNIQUE (user_id, idempotency_key)
);

CREATE INDEX idx_payment_order_created
    ON payment(order_id, created_at);

CREATE TABLE webhook_event (
    provider_event_id VARCHAR(128) PRIMARY KEY,
    payment_id        VARCHAR(64),
    event_type        VARCHAR(64) NOT NULL,
    payload_reference VARCHAR(256),
    received_at       TIMESTAMP NOT NULL,
    processed_at      TIMESTAMP
);
```

This is illustrative. Production schema choices depend on database, merchant/account scoping, provider constraints, retention, encryption, and data governance. An order-level active-attempt invariant needs an explicit transactional implementation; the schema above alone does not enforce it.

## 14. Key Interview Trade-offs and Clarifications

1. **Why hosted checkout?** Reduces direct handling of cardholder data and can reduce PCI DSS scope, depending on integration and implementation.
2. **Why both return URL and webhook?** Return URL serves browser UX; webhook provides server-to-server notification. Neither should be blindly trusted without verification.
3. **Why Payment separate from Order?** An order can have multiple payment attempts.
4. **Why both client and gateway idempotency?** They protect different request boundaries.
5. **Why not rely only on idempotency key?** A client can choose a different key; server-side order-level concurrency control is also needed.
6. **Why reconciliation?** A timeout or process crash can leave the local result unknown even when the gateway completed the charge.
7. **Why queue?** It decouples downstream work and absorbs bursts; it does not remove the need for synchronous checkout semantics and backpressure.
8. **Can the entire workflow be ACID?** Not across independent services and an external gateway. Use local transactions, idempotency, outbox/inbox patterns, and reconciliation.

## 15. Open Questions for a Real Design

Before implementation, clarify:
- Which payment methods and gateway/provider are supported?
- Does the provider support idempotency for checkout creation and charge operations? What is its retention window?
- What are the exact provider payment states and webhook signature rules?
- Can a customer have multiple simultaneous orders/payments?
- What is the policy for payment timeout, late success, refund, and cancellation?
- What are the required notification channels and delivery guarantees?
- What are the expected peak-to-average traffic ratio, latency SLO, and availability target?
- What are the data retention, privacy, PCI DSS, and regional requirements?

## 16. Summary

The core design is:

- The client initiates payment using an authenticated request and an idempotency key.
- The Payment Processor validates order ownership and amount, then creates or retrieves a payment attempt atomically.
- The processor creates a hosted checkout session with the gateway and returns a checkout URL.
- The browser redirects to the gateway-hosted page.
- The gateway redirects the browser back for user experience and independently sends a signed webhook to the backend.
- The backend verifies and deduplicates the webhook, updates payment state, and emits durable events to update the order and notify the customer.
- Retries reuse the same idempotency key for the same logical attempt.
- Gateway calls use a stable gateway idempotency reference where supported.
- Reconciliation resolves payments whose outcome is unknown.
- Horizontal scaling, load balancing, queues for asynchronous work, and database durability support peak traffic and availability.

**Most important principle:** never infer that a payment failed merely because a request timed out, and never infer that it succeeded merely because the browser returned to a success page. Resolve uncertain outcomes against the gateway and make every retry/state transition safe.
