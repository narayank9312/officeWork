# Project explanation-round guide

Use this with [architecture.md](./architecture.md), which contains the **Business Requirements, Infrastructure, HLD and LLD diagrams**.

## 1. Thirty-second introduction

> Fieldwork is a responsive product catalogue MVP. Customers can browse five featured products, explore category-specific top-rated and additional products, search the catalogue, view details and submit an enquiry. I built a React TypeScript client and a Node Express TypeScript API. All product data passes through the backend, and enquiries result in a real email delivered to a local Mailpit sales inbox. I focused on replaceable product/email adapters and a tested foundation rather than a throwaway frontend-only prototype.

## 2. Five-minute demonstration script

### Start the application

```bash
docker compose up --build
```

- Catalogue: http://localhost:8080
- Mailpit inbox: http://localhost:8025
- API health: http://localhost:3001/api/health

### Demonstrate the business journey

1. **Home:** point out the five featured products. Explain that ranking happens on the backend by rating descending, review count descending and product ID for a deterministic final tie.
2. **Category:** open a category. Point out three top-rated products and the separate additional-products section. The groups do not overlap.
3. **Search:** enter `cotton` and click Search. Explain that the backend performs case-insensitive substring matching over title and description; category words filter to matching categories (`men` excludes `women`), and blank search is rejected rather than returning everything.
4. **Details:** open a tile. The client sends only the product ID to the backend and receives the product details through `/api/products/:id`.
5. **Enquiry:** open the form, submit a name/email and optional message, and show the Thank you state.
6. **Sales inbox:** open Mailpit and show the actual email, recipient, subject and submitted details. Emphasise that success is shown only after SMTP hand-off succeeds.

Useful failure demonstrations, if asked:

- Search for a nonsense term to show the empty state.
- Submit an invalid email to show browser/server validation.
- Stop Mailpit before an enquiry to demonstrate that the UI reports an error and does not falsely claim success. Restart it afterward with `docker compose up -d mailpit`.

## 3. How to explain each diagram

### Business Requirements diagram

Start with the actors and outcomes, not the technology:

- **Customer:** discover products and make an enquiry with minimal friction.
- **Sales:** receive a real, actionable email containing the product and customer reply details.
- **Entrepreneur:** validate the product vision using a foundation that can change providers and branding without a rewrite.
- The acceptance flow is home/category/search → details → enquiry → email + confirmation.
- The business rules live on the backend so another client or product source cannot bypass them.

### Infrastructure diagram

Clearly separate what exists from what is proposed:

- **Implemented locally:** Nginx serves the React build and proxies `/api`; the Node container owns providers; Mailpit provides SMTP and a local inbox; Docker Compose starts everything.
- **No application database:** Fake Store is the product source, product caching is in memory, and email is the enquiry record for this PoC.
- **No secrets or paid accounts:** configuration defaults work locally and `.env.example` documents overrides.
- **Proposed AWS only:** Route 53/CloudFront/ALB front ECS Fargate services, SES replaces Mailpit, CloudWatch handles logs/alarms and Secrets Manager handles credentials. No AWS infrastructure is claimed as deployed.

### HLD diagram

Walk left to right:

1. Route pages and reusable UI components call one typed frontend API client.
2. Nginx provides same-origin static hosting and API proxying.
3. Express performs HTTP validation/security and delegates business rules to services.
4. `CatalogService` owns ranking, category grouping, search and detail operations.
5. `EnquiryService` verifies the real product and composes an escaped email.
6. `ProductSource` and `EmailSender` are ports; Fake Store and SMTP are current adapters.

The key sentence:

> Routes handle HTTP, services handle business policy, and adapters handle external protocols. That is why a future CMS, database or SES integration does not require rewriting the React pages.

### LLD diagram

Choose one catalogue flow and the enquiry flow rather than reading every field:

- **Catalogue:** `FakeStoreProductSource` validates upstream data, uses a five-minute cache and coalesces concurrent requests. The service always receives the same validated product shape.
- **Enquiry:** Zod validates the body, the backend looks up the product by ID, customer input is escaped for HTML email, and only the configured sales address is used as recipient.
- **Success/failure truthfulness:** a 201/thank-you follows SMTP acceptance; product not found is 404; provider/email failure is a safe 502; form values remain available for retry.
- **Frontend async handling:** `useRemoteData` owns loading/data/error/retry and aborts browser reads during cleanup.

## 4. Decisions you should be ready to defend

| Decision | Short defence |
|---|---|
| React web, not native mobile | One responsive client covers the MVP faster and avoids maintaining two native codebases. |
| Node + Express TypeScript | Shares the client language and keeps a small, explicit backend boundary. |
| No direct Fake Store calls from React | Protects provider credentials/control, centralises validation/business rules and makes the provider replaceable. |
| Five featured products computed from ratings | Avoids brittle hard-coded upstream IDs; editorial IDs can later replace this policy inside `CatalogService`. |
| Three top-rated per category | A reasonable, documented assumption that leaves visible additional products; the count is configurable in the service. |
| No database | Not required by the brief. Fake Store owns products and email is the enquiry record; adding a database now would add unsupported assumptions. |
| Mailpit | Proves real email delivery locally without paid services or reviewer accounts; production would use SES/another adapter. |
| Plain CSS and components | The visual identity is still evolving, so no component-library redesign is forced later. |
| In-memory five-minute cache | Reduces upstream traffic and request coalescing is enough at PoC scale; distributed caching is deferred until evidence justifies it. |
| Synchronous email hand-off | Gives the customer truthful feedback; a queue should be introduced only with explicit delivery/retry semantics. |

## 5. Quality evidence to mention

Run:

```bash
npm run check
npm audit --audit-level=moderate
```

Current results:

- **26 tests passed:** 21 backend and 5 frontend.
- Strict TypeScript checks and both production builds pass.
- Dependency audit reports zero vulnerabilities.
- Docker/Nginx/API/Mailpit smoke test verified the complete journey and inspected the delivered email recipient, subject and content.

Tests cover ranking/ties, category grouping, search filtering, detail/not-found responses, validation, escaped HTML email, email failure, provider schema/cache, frontend navigation/search/category and enquiry success/failure.

## 6. Likely questions and concise answers

### Where is the database?

There is no application database in this PoC. Product metadata belongs to Fake Store, the backend caches it in memory for five minutes, and enquiries are recorded in email. I would add persistence only for owned catalogue data, editorial curation or a confirmed enquiry back-office requirement.

### What if Fake Store changes or disappears?

The React app does not know about it. Implement a new `ProductSource` adapter and wire it in `server/src/index.ts`. Catalogue service rules and REST routes remain unchanged. Provider schema validation prevents malformed upstream data leaking into the UI.

### What if the email provider changes?

Implement `EmailSender`—for example an Amazon SES adapter—and replace SMTP in the composition root. The enquiry form, product lookup and email composition stay the same.

### Why not store enquiries before sending email?

The brief only requires email. Synchronous hand-off keeps the success semantics simple and avoids claiming durability the system does not have. Persistence with queued retries is a valid next step when delivery SLAs and back-office workflows are defined.

### How does this scale?

First scale the stateless web/API containers. Add a distributed cache only when multiple-instance consistency or measured upstream pressure requires it. Add owned storage/search when the real catalogue size and query requirements are known; do not add Elasticsearch to a roughly 20-product PoC.

### What security controls exist?

Zod validation, provider response validation, positive IDs/length limits, a 10 KB JSON limit, Helmet/Nginx headers, same-origin API access, IP rate limiting, server-selected email recipient, escaped HTML email, safe error messages and no enquiry bodies in logs. Production still needs tuned CSP, anti-bot controls, secrets management and deployment hardening.

### What would you do with another day?

Prioritise Playwright + accessibility checks in CI, production SES and ECS deployment, and OpenAPI-generated client/server contracts. Add editorial featured selection and persistent enquiry retry status only after the business workflow is validated.

## 7. Closing statement

> The delivered scope is deliberately small, but every acceptance flow works end to end. The most important design choice is not the framework—it is the separation of business policy from external providers. That makes the MVP usable today and replaceable in the areas the entrepreneur already expects to change.
