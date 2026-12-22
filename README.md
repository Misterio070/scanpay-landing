# ScanPay

[Open the service](https://misterio070.github.io/scanpay-landing/) · [Agent guide](SKILL.md) · [OpenAPI](scanpay.openapi.json) · [Machine-readable prices](offers.json)

## Compare paid API results

When two providers return HTTP 200, one may still miss the required field, return old data or charge more than quoted. [Build a request locally](https://misterio070.github.io/scanpay-landing/workflows.html) or use [the synthetic fixtures](workflows.json) to check how your client handles the response.

| Example | First result | Second result |
| --- | --- | --- |
| [Weather](https://misterio070.github.io/scanpay-landing/workflows.html#weather) | Refresh a 420-second reading with a 300-second limit | Accept a 90-second reading |
| [Translation](https://misterio070.github.io/scanpay-landing/workflows.html#translation) | Reject the missing target field | Accept the requested language code |
| [Web extraction](https://misterio070.github.io/scanpay-landing/workflows.html#extraction) | Reconcile a reported charge above the quote | Accept the matching charge |

[Delivery Check](https://misterio070.github.io/scanpay-landing/delivery.html) costs 0.02 USDC per 1–10 redacted observations on Base. A full batch costs 0.002 per observation. Checks use the supplied facts only. They cannot confirm a transfer or the truth of the underlying data.

Use a fresh order ID per new purchase. Check capacity and the exact x402 v2 terms in your own approved client before authorizing once. If a reply goes missing, [reconcile the original order](https://github.com/Misterio070/scanpay/blob/main/docs/delivery-check.md#recover-a-missing-response). Recovery depends on retained state.

## Check code before running it

- [Quick Screen](https://misterio070.github.io/scanpay-landing/?scan=quick) gives a verdict and up to ten findings for 0.02 USDC.
- [Full Scan](https://misterio070.github.io/scanpay-landing/?scan=full) adds suggested fixes where supported for 0.10 USDC. Validate its [JSON structure](full-response.schema.json) locally. The legacy oracle_signature field is an unkeyed report fingerprint. Verify payment separately.
- [Team review pilot](https://misterio070.github.io/scanpay-landing/pilot.html) covers one scoped Python or TypeScript pull request and one follow-up for 25 USDC. Request availability first.

Never include customer data, private source, keys, wallet details or payment proofs in a public inquiry.
