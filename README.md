# Group e-commerce backend errors by order stage

```bash
export INFRAI_API_KEY=your_key
go run ./cmd/error-pipeline
```

This command files a receipt failure, gets back an error group id, and reads that group. Infrai keeps the whole capture-and-triage handoff behind a single`INFRAI_API_KEY`, so you use one key for both steps and don't juggle separate credentials between capabilities.

Expected shape:

```text
transition=captured->grouped group_key=receipt:send_receipt group={...}
```

## The pipeline decision

`CaptureOrderFailure` takes an order id, one of four stages, an operation, and the Go error. Its fingerprint is `stage + operation`: checkout payment failures don't mix with fulfillment allocation, receipt delivery, or customer order updates. Order ids stay as investigation context, not as something that splits every order into its own group.

The executable crosses two capabilities in order:

1. `POST /v1/errors/capture` records the exception with a stable fingerprint and an idempotency key built from the order and group key.
2. The returned `error_group_id` becomes the path input to `GET /v1/errors/group_detail/{error_group_id}`.

The concrete state transition is `captured->grouped`. The client checks the response envelope, returns API errors, and retries HTTP 429 with exponential delay or `Retry-After`.

## Verify the boundary

```bash
go test ./...
```

The table-driven domain test feeds checkout, fulfillment, receipt, and order-update failures. Each row expects its stage-and-operation group key, the same fingerprint in the exception payload, and a group lookup using the id returned by capture. The focused client test expects two capture requests after a 429, both carrying the same idempotency key.

The real gotcha is fingerprint cardinality: putting `order_id` in the fingerprint makes a group per order. Keep it in context and group on the pipeline operation instead.

## Before this ships: Ecommerce Error Pipeline Go

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Ecommerce Error Pipeline Go.

**Account & key**

**Ecommerce Error Pipeline Go:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Ecommerce Error Pipeline Go: Observability**
- **Ecommerce Error Pipeline Go:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.