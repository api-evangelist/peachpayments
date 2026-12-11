# Peach Payments

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Peach Payments is a pan-African payment orchestration gateway founded in 2012 in Cape Town, South Africa, operating across South Africa, Kenya, and Mauritius. Its PCI DSS Level 1 platform exposes REST APIs for Checkout (Hosted, Embedded, Embedded Express), server-to-server Payments, Payment Links, Payouts, and Reconciliation, supporting cards plus local methods like PayShap, Capitec Pay, 1Voucher, Mobicred, M-PESA, and MauCAS in ZAR, KES, and MUR.

**Areas:** Payments · Fintech · Africa · Payment Gateway · Checkout · Payouts

## Peach Payments on APIs.io

Everything profiled for Peach Payments is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/peachpayments/](https://apis.io/providers/peachpayments/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Peach Payments Authentication API](https://apis.io/apis/peachpayments/peachpayments-authentication-api/) — OAuth 2.0 token generation for Checkout, Payouts, and Reconciliation.
- [Peach Payments Checkout API](https://apis.io/apis/peachpayments/peachpayments-checkout-api/) — Hosted, Embedded, and Embedded Express checkout sessions.
- [Peach Payments Payment Links API](https://apis.io/apis/peachpayments/peachpayments-payment-links-api/) — Shareable, single-use and bulk payment links.
- [Peach Payments API](https://apis.io/apis/peachpayments/peachpayments-payments-api/) — Server-to-server debit and refund transactions.
- [Peach Payments Payouts API](https://apis.io/apis/peachpayments/peachpayments-payouts-api/) — Merchant-initiated payouts and bank account verification.
- [Peach Payments Reconciliation API](https://apis.io/apis/peachpayments/peachpayments-reconciliation-api/) — Settlement and transaction reconciliation reporting.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Peachpayments Webhooks](https://apis.io/asyncapis/peachpayments/peachpayments-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [peachpayments](https://apis.io/servers/peachpayments/peachpayments/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Peach Payments Agentic Access](https://apis.io/agentic-access/peachpayments/peachpayments-agentic-access/)

#### JSON Schema (15)

The data models the API reads and writes.

- [BankAccountVerifyRequest](https://apis.io/schemas/peachpayments/peachpayments-bank-account-verify-request/)
- [CheckoutRequest](https://apis.io/schemas/peachpayments/peachpayments-checkout-request/)
- [CheckoutResponse](https://apis.io/schemas/peachpayments/peachpayments-checkout-response/)
- [CheckoutStatusResponse](https://apis.io/schemas/peachpayments/peachpayments-checkout-status-response/)
- [MerchantSpecsRequest](https://apis.io/schemas/peachpayments/peachpayments-merchant-specs-request/)
- [MerchantSpecsResponse](https://apis.io/schemas/peachpayments/peachpayments-merchant-specs-response/)
- [OAuthTokenRequest](https://apis.io/schemas/peachpayments/peachpayments-oauth-token-request/)
- [OAuthTokenResponse](https://apis.io/schemas/peachpayments/peachpayments-oauth-token-response/)
- [PaymentLinkRequest](https://apis.io/schemas/peachpayments/peachpayments-payment-link-request/)
- [PaymentLinkResponse](https://apis.io/schemas/peachpayments/peachpayments-payment-link-response/)
- [PaymentRequest](https://apis.io/schemas/peachpayments/peachpayments-payment-request/)
- [PaymentResponse](https://apis.io/schemas/peachpayments/peachpayments-payment-response/)
- [PayoutRequest](https://apis.io/schemas/peachpayments/peachpayments-payout-request/)
- [PayoutResponse](https://apis.io/schemas/peachpayments/peachpayments-payout-response/)
- [ReconciliationResponse](https://apis.io/schemas/peachpayments/peachpayments-reconciliation-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Peachpayments Context](https://apis.io/jsonld/peachpayments/peachpayments-context/)

#### Collections (12)

Postman and Open Collection request collections.

- [Peach Payments Authentication API](https://apis.io/collections/peachpayments/open-peachpayments-authentication-api/)
- [Peach Payments Authentication Checkout API](https://apis.io/collections/peachpayments/open-peachpayments-checkout-api/)
- [Peach Payments Authentication Payment Links API](https://apis.io/collections/peachpayments/open-peachpayments-payment-links-api/)
- [Peach Authentication Payments API](https://apis.io/collections/peachpayments/open-peachpayments-payments-api/)
- [Peach Payments Authentication Payouts API](https://apis.io/collections/peachpayments/open-peachpayments-payouts-api/)
- [Peach Payments Authentication Reconciliation API](https://apis.io/collections/peachpayments/open-peachpayments-reconciliation-api/)
- [Peach Payments Authentication API](https://apis.io/collections/peachpayments/postman-peachpayments-authentication-api/)
- [Peach Payments Authentication Checkout API](https://apis.io/collections/peachpayments/postman-peachpayments-checkout-api/)
- [Peach Payments Authentication Payment Links API](https://apis.io/collections/peachpayments/postman-peachpayments-payment-links-api/)
- [Peach Authentication Payments API](https://apis.io/collections/peachpayments/postman-peachpayments-payments-api/)
- [Peach Payments Authentication Payouts API](https://apis.io/collections/peachpayments/postman-peachpayments-payouts-api/)
- [Peach Payments Authentication Reconciliation API](https://apis.io/collections/peachpayments/postman-peachpayments-reconciliation-api/)

#### Overlays (7)

OpenAPI overlays, including conversational phrasing for each operation.

- [Peach Payments Authentication Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-authentication-api-phrasing-overlay/)
- [Peach Payments Checkout Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-checkout-api-phrasing-overlay/)
- [Peach Payments Openapi Overlay](https://apis.io/overlays/peachpayments/peachpayments-openapi-overlay/)
- [Peach Payments Payment Links Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-payment-links-api-phrasing-overlay/)
- [Peach Payments Payments Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-payments-api-phrasing-overlay/)
- [Peach Payments Payouts Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-payouts-api-phrasing-overlay/)
- [Peach Payments Reconciliation Api Phrasing Overlay](https://apis.io/overlays/peachpayments/peachpayments-reconciliation-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Peach Payments API Rules](https://apis.io/rules/peachpayments/peachpayments-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Peach Payments Authentication](https://apis.io/security/peachpayments/peachpayments-authentication/)
- [Peach Payments Domain Security](https://apis.io/security/peachpayments/peachpayments-domain-security/)
- [Peach Payments Trust Center](https://apis.io/security/peachpayments/peachpayments-trust-center/)
- [Peach Payments Vulnerability Disclosure](https://apis.io/security/peachpayments/peachpayments-vulnerability-disclosure/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [Peach Payments Plans Pricing](https://apis.io/plans/peachpayments/peachpayments-plans-pricing/)
- [Peach Payments Price Estimates](https://apis.io/plans/peachpayments/peachpayments-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Peach Payments Rate Limits](https://apis.io/rate-limits/peachpayments/peachpayments-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Peach Payments Finops](https://apis.io/finops/peachpayments/peachpayments-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.peachpayments.com)
- [Documentation](https://developer.peachpayments.com/)
- [Getting started](https://developer.peachpayments.com/docs/product-portfolio-overview)
- [API reference](https://developer.peachpayments.com/reference)
- [Pricing](https://www.peachpayments.com/fees)
- [Sign up](https://www.peachpayments.com/get-started)
- [Support](https://www.peachpayments.com/contact)
- [Changelog](https://developer.peachpayments.com/changelog)
- [Blog](https://www.peachpayments.com/scale)
- [Terms of service](https://www.peachpayments.com/legal)
- [Privacy policy](https://www.peachpayments.com/legal)
- [Status](https://status.peachpayments.com)

## API Evangelist rating

**Kin Score 67.2** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 57.6 |
| Contract governance | 31.8 |
| Operational transparency | 50.0 |
| Developer ergonomics | 75.6 |
| Access clarity | 85.1 |

**Agent readiness 30.0** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 44.6** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/peachpayments/](https://apis.io/providers/peachpayments/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Peach Payments: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/peachpayments/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
