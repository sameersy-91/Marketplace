# Documentation Coverage Report: `sample-docs/orders-api.md`

## SECTION 1: Summary Statistics

### Required API sections

| Section | Status | Location |
|---|---|---|
| Description | Present | Line 3 |
| Authentication | **Missing** | — |
| Parameters | Present (weak) | Lines 5–10 |
| Response | Present (weak) | Lines 12–14 |
| Error codes | **Missing** | — |
| Example | Present (incomplete) | Lines 16–20 |
| Rate limits | **Missing** | — |

**Result:** 4 of 7 required sections present, 3 of 7 missing. Of the 4 present, Parameters, Response, and Example are shallow, and none is fully documented.

### Parameters

| Measure | Count |
|---|---|
| Total parameters documented | 4 (`customer_id`, `items`, `coupon`, `notes`) |
| Fully documented (type, required/optional, description, constraints) | 0 |
| Partially documented (name and a short description only) | 4 |
| Missing type | 4 |
| Missing required/optional status | 4 |

### Examples

| Measure | Count |
|---|---|
| Examples present | 1 |
| Examples showing HTTP method | 0 |
| Examples showing request body | 0 |
| Examples showing headers | 0 |
| Examples showing a response | 0 |
| Parameters exercised in the example | 0 of 4 |

---

## SECTION 2: Detailed Findings

### 2.1 Missing sections

- **Authentication (absent).** No statement of how the client authenticates. This applies to every call and is the first thing a reader needs. Nothing appears in lines 1–25.
- **Error codes (absent).** No list of status codes or error payloads. The reader cannot tell what a failed order creation looks like.
- **Rate limits (absent).** No limits, quotas, or retry guidance.
- **HTTP method and endpoint (incomplete).** The title (line 1) and body never state the method or full path. The method only appears implicitly through the `curl` call on line 19, which does not show one.

### 2.2 Parameters

| Line | Parameter | Type | Required | Description quality | Issue |
|---|---|---|---|---|---|
| 7 | `customer_id` | Missing | Missing | "the customer" | Circular; does not say what identifies a customer or where to obtain the ID |
| 8 | `items` | Missing | Missing | "the items" | Circular; no structure (array of objects? which fields?) |
| 9 | `coupon` | Missing | Missing | "a coupon" | Does not say whether it is optional, what format it takes, or how it is applied |
| 10 | `notes` | Missing | Missing | "notes" | Restates the name; no length limit or purpose |

Additional gaps:
- No parameter has a sample value.
- No parameter states constraints (max length, allowed values, minimum item count).
- The parameters are presented as a flat list, so nested fields under `items` are not documented at all.

### 2.3 Response

- **Line 14:** "A JSON object is returned by the endpoint." This names no fields, no status code, and no schema.
- The reader cannot tell what identifies the created order (for example, an order ID) or what its initial status is.
- Line 24 says processing is asynchronous, but the Response section does not mention that the returned object may precede final processing. The two sections conflict in what the reader should expect.

### 2.4 Example

- **Lines 18–20:** The only example is `curl https://api.example.com/orders`.
  - No HTTP method (`-X POST`), so the reader may send a GET.
  - No `Content-Type` or `Authorization` header.
  - No request body, so none of the four parameters appear.
  - No sample response, so the reader cannot check their result.
  - The example is inconsistent with the documented parameters: it demonstrates none of them.

### 2.5 Undefined jargon and unexplained terms

| Line | Term | Issue |
|---|---|---|
| 24 | "idempotency" | Not defined. A new reader does not know what it guarantees or how to use it. |
| 24 | "pass the right values" | Vague. The reader does not know which values or what happens if they are wrong. |
| 24 | "webhook" | Not defined. No event name, payload shape, or registration method is given. |
| 24 | "processed asynchronously" | Not explained. The reader does not know how long processing takes or how to check the outcome besides the webhook. |
| 9 | "coupon" | Domain term used without explanation of what a coupon is in this system. |

### 2.6 Idempotency and webhook (line 24)

- The line says the endpoint "uses idempotency for safety" but gives no header name, key format, or retention window. A client cannot implement it from this text.
- The webhook is mentioned but not documented: no event name, no payload, no signature verification, and no setup steps.

---

## SECTION 3: Priority Recommendations

1. **Add an Authentication section** describing how to obtain and send credentials (header name, token format). This affects every request, so it has the highest impact on whether a reader can make a first call.
2. **Document each parameter in a table** with columns for type, required/optional, description, constraints, and example value, covering `customer_id`, `items`, `coupon`, and `notes` (lines 7–10). Also document the fields inside `items`.
3. **Replace the example on lines 18–20** with a complete request: method, endpoint, headers, a JSON body that uses all four parameters, and a sample response.
4. **Define the idempotency mechanism** on line 24: name the header (for example `Idempotency-Key`), state its expected format, and state how long keys are retained and what happens when a key is reused.
5. **Document the webhook** referenced on line 24: give the event name, the payload fields, how to register a callback URL, and how to verify the signature.
6. **Add an Error codes section** listing status codes, error body shape, and the cause and fix for each common error (for example, invalid `customer_id`, empty `items`).
7. **Expand the Response section** on line 14 with the field list, a status code for success, and an explanation that the initial response may show a pending state while processing completes.
8. **State the HTTP method and full endpoint path** in the title area, so the reader does not have to infer them from the example.
9. **Add a Rate limits section** with request quotas and retry guidance, or state explicitly that no limits apply.
10. **Define "coupon" and "customer_id"** in the parameter table so a new reader knows what each refers to.
