# Store setup status

Track public progress only. Do not add secrets, recovery codes, buyer data or private purchase links.

| Area | Starting state | Completion evidence |
| --- | --- | --- |
| Business identity and copy | Generic placeholders | Pending owner facts |
| Own GitHub repository | Done | github.com/Benego001/Ebook-stores, branch main. Fresh history from the clean starter (62 files, package.json at root). Claude write access confirmed by a successful push on 2026-12-09. |
| Domain and Cloudflare | Not configured | Pending own account, DNS and HTTPS |
| Independent D1 and private R2 | Not created | Pending own resources and privacy checks |
| Owner login and authenticator | Not initialized | Pending private setup |
| Catalog, covers and PDFs | Empty | Pending owner uploads |
| Provider and currencies | Disabled | Pending approval, own keys and sandbox verification |
| Resend and support inbox | Disabled | Pending domain verification and delivery tests |
| Privacy, terms, refunds, cancellation | Needs owner rules | Pending review and publication |
| Meta Pixel and CAPI | Disabled | Optional owner decision |
| Checkout reminders | Disabled | Optional owner decision |
| Mobile, payments, files | Local tests only | Pending own-domain checks |
| Live launch | Not deployed | Pending actual deployment and authorized verification |

## Session notes

### 2026-12-09
- Starter reviewed before upload: no hardcoded credentials, no third-party data, SEED_BOOKS empty. Outside services contacted by the code: Flutterwave, Bachs, Resend, Meta, exchange-rate APIs.
- Local checks: npm run check passed; npm test 107/107 passed (one timing test failed once and passed on rerun).
- Claude can read and write the repository and run commands. No Cloudflare access yet, so nothing has been deployed.
- Owner has not answered the first intake questions yet (business name, domain, email, payment accounts, currency and time zone, books, branding, policies, tracking).

### Next actions
1. Owner answers the intake questions.
2. Claude fills store.config.json and runs npm run configure once the domain and support email are known.
3. Owner creates or confirms the Cloudflare account and domain; Claude guides the DNS check and Workers Builds connection.
