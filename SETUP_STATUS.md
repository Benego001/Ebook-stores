# Store setup status

Track public progress only. Do not add secrets, recovery codes, buyer data or private purchase links.

| Area | Starting state | Completion evidence |
| --- | --- | --- |
| Business identity and copy | In progress | store.config.json set to Global Wellness Organisation, support globalwellnessorganisation@gmail.com, draft health-focused copy. Logo redrawn as SVG from owner's heart-and-leaf design. Domain still empty. |
| Own GitHub repository | Done | github.com/Benego001/Ebook-stores, branch main. Fresh history from the clean starter (62 files, package.json at root). Claude write access confirmed by a successful push on 2026-12-09. |
| Domain and Cloudflare | In progress | Domain globalwellnessorg.online (Namecheap), nameservers moved to owner's Cloudflare account per owner on 2026-12-11. npm run configure set custom-domain route and PUBLIC_ORIGIN https://globalwellnessorg.online. Not deployed yet. |
| Independent D1 and private R2 | Named, not created | Worker ebook-stores (renamed 2026-12-12 to match the Worker the owner created), D1 globalwellness-store, R2 globalwellness-books. Created by npm run deploy on first Workers Build. |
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

- Owner answers (2026-12-09): name Global Wellness Organisation; no domain yet; support email globalwellnessorganisation@gmail.com; payments via Bachs only; logo supplied; no-refund policy; Meta Pixel and CAPI required.
- Open issues: Bachs does not collect NGN, so Nigerian buyers cannot pay unless Flutterwave is added. Receipts cannot be sent from a Gmail address; a verified domain sender is needed (Gmail stays the reply and support address). The no-refund notice must still cover undelivered or broken files.
- Pending: domain name, Bachs account approval and currencies, Flutterwave decision, Pixel ID, base currency and time zone, books, registration status, support response time, checkout reminders.

### Next actions
1. Owner picks and buys a domain (Cloudflare Registrar suggested), then Claude runs npm run configure.
2. Owner confirms which Bachs currencies are approved and decides on Flutterwave for NGN.
3. Owner supplies the Meta Pixel ID; the CAPI token goes into the owner portal later.

### 2026-12-11
- Owner bought globalwellnessorg.online (plans a .com later for Brevo bulk email) and added it to Cloudflare.
- Configured domain and resource names; npm run check, npm test (107/107) and npm run build (dry run) passed.
- Next: owner enables R2 billing, connects this repo in Workers Builds (Worker name globalwellness-store, build command npm run check, deploy command npm run deploy), and sets AUTHOR_INITIAL_PASSWORD as a private build variable.

### 2026-12-12
- Cloudflare Worker was created as ebook-stores with default build settings (npm run build / npx wrangler deploy, no build variables), so builds failed on the Worker name mismatch and setup never ran. Changed worker_name to ebook-stores.
- Owner to set build command npm run check, deploy command npm run deploy, add AUTHOR_INITIAL_PASSWORD (encrypted) and add Account D1 Edit to the "ebook-stores build token", then retry.
- Old parking DNS records removed by owner; domain not yet attached to the Worker.
- Claude set build command npm run check and deploy command npm run deploy in Workers Builds; build token already had Account D1 Edit. Owner added AUTHOR_INITIAL_PASSWORD as an encrypted build secret.
- Build 2eeeaa6a succeeded: setup created secrets, applied D1 migrations, verified private R2, uploaded Worker and attached custom domain globalwellnessorg.online.
- Verified live in a browser: storefront https://globalwellnessorg.online/books/ shows Global Wellness Organisation branding and empty catalog; owner portal https://globalwellnessorg.online/books/author/ shows the login form.
- Next: owner logs in, changes password, enables authenticator, saves recovery codes; then Bachs keys and webhooks, Resend domain, Meta Pixel/CAPI, policies, first book.
- Owner signed in, changed the initial password, enabled authenticator login and stored recovery codes privately.
- Bachs sandbox: Claude created webhook destination "Wellness store sandbox" -> /books/api/bachs/webhook/test with checkout.completed, checkout.expired, collection.succeeded, collection.failed, collection.underpaid. Owner created a sandbox API key scoped to Payments: Write only (no payouts) and saved key and signing secret in the portal. Portal key check: accepted.
- Checkout mode set to Test. Ready currencies in test mode: GHS, KES, MWK, RWF, TZS, UGX, XAF, XOF, ZMW. NGN inactive (no Flutterwave).
- Bachs live payments still need the owner's business verification ("Name someone else to act for the business").
- Next: first book (cover, PDF, descriptions, price), Resend sending domain, sandbox test purchase, Meta Pixel/CAPI, policies.
- Owner decisions 2026-12-12: first book "7 Natural Steps to Lower Blood Pressure" at NGN 5,000; refund policy is a 30-day money-back guarantee that the owner honours (replaces the earlier "no refunds" answer); owner confirmed the three reader screenshots are real.
- Image support for book descriptions added and deployed (commit 0f500af).
- Book draft started in the portal by Claude (title, link, subtitle, author, category, price, card summary, sales copy). Owner to upload cover, PDF and the three reader images, then save.
- 2026-12-13: book saved with new cover (title matches PDF), red opening headline, 3 reader images, 300 genuine earlier Selar sales. Owner uploaded the private PDF; book available.
- Sandbox purchase in GHS 43.54 (MTN Mobile Money sandbox) succeeded end to end: Bachs confirmed, download page opened, PDF link returned application/pdf 686,030 bytes (same as the source file). Public sales count stayed at 300, so test sales are excluded as intended.
- Not yet verified: receipt email (Resend not configured). Remaining before live: Resend domain, Bachs business verification and live key/webhook, policies, Workers Paid, Meta Pixel/CAPI, switch to live, one real purchase.
- Resend: domain globalwellnessorg.online verified (eu-west-1, auto-configured DNS through Cloudflare). Owner created a sending-only key limited to that domain and saved it in the portal with sender books@globalwellnessorg.online, name Global Wellness Organisation, replies to the support Gmail. Portal test email reached the inbox.
- Second sandbox purchase in KES 471 (Airtel Kenya sandbox) succeeded; download page reports the receipt was accepted by the mail service. Owner to confirm receipt arrival and working links.
- Owner confirmed the sandbox receipt arrived and its PDF link downloads when opened in the signed-in browser. Test-order links need the portal session; the session cookie is SameSite=Strict, so open test links by pasting them into the address bar. Live customers need no sign-in.
- Email delivery: done. Next: Bachs business verification (owner), then live key/webhook, policies, Workers Paid, Meta Pixel/CAPI, live switch and one real purchase.
- Added a Terms and refunds page (/books/terms/) with the 30-day money-back guarantee (refund_days and seller_country in store.config.json), delivery, licence, health disclaimer and contact details. Linked from the footer and the checkout note. Existing privacy page kept. Tests 107/107.
