# Wave 1f | obgyn

GitHub `1terryshaw/doineedaobgyn` | `feat/wave1f-canary-dec21` | Verified master base `9eb9641` | December 21, 2026

## Files changed

- `app/api/owner-central-redirect/route.ts` adds the missing bridge. It matches barber `a25a630` byte for byte and calls this site's `getAuthFromCookies` and `verifyOwnerAccess`.
- `app/owner/[slug]/page.tsx` adds the barber POST form above the existing dashboard. No owner credential appears in the form.
- `app/pricing/page.tsx` replaces both the shared table and the separate HealthLeadsPlusCard with one local table. It keeps the canonical URL.
- `app/pricing/PricingTable.tsx` uses the barber cards and the doineedaobgyn.com sample request with trade-specific wording.
- `components/pizzazz/ShareButtons.tsx` omits email sharing only on the pricing route.
- `app/layout.tsx` normalizes punctuation in shared metadata inherited by pricing.
- `lib/vertical.config.ts` normalizes punctuation, including the description in the pricing page's organization data. The emergency banner, disclaimer and indexing settings are unchanged.
- `BUILD-REPORT.md` records the implementation and verification.

## Verification

- This repo had no test suite or test script. The barber tests were not added. The checks below ran against the local application.
- `npm run type-check -- --incremental false` passed.
- Local Next.js GET `/pricing` returned 200. Parsed the complete HTML, including the shared layout. Exactly three cards rendered in order, Free ($0), Sales Team ($49) and Sales Team + Agentic Growth Engine ($199). All three link to `/claim` with "Claim Your Free Listing". Both paid cards show "7-day free trial included."
- Verified the exact subheading, CA$49/CA$199 plus HST in Canada, US$49/US$199 with no HST in the US, claiming before a dashboard upgrade and a card up front for the trial. No other prices, legacy offers, mailto links or long dashes appeared.
- 12/12 local POST checks passed with synthetic cookies and a loopback mock. Missing, malformed, mismatched, expired, unclaimed or revoked credentials and lookup failures returned 303 to login. Only the valid owner received a 303 to billing's `/api/owner-entry` with the expected vertical, slug and encoded token.

## Production site bridge environment

- `BILLING_SERVICE_URL`
- `BILLING_VERTICAL_SLUG`
- `NEXT_PUBLIC_BASE_URL`
- `NEXT_PUBLIC_SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`

## Deviations and scope

The shared template marks the pricing table as locked. The new table lives beside the pricing page to preserve shared components and existing billing flows. Shared header and metadata adjustments keep the complete route free of mailto links and long dashes. The site config uses the apex host. The owner adapter uses the registry www host as specified. The rendered route retained the emergency call link and disclaimer link.

No project database access, live billing calls, pushes, merges or deployments.
