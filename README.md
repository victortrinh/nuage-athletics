# Nuage Athletics

Landing page + email capture for the spring 2027 drop. Commerce is stubbed behind an
adapter interface and not wired to any page yet.

**Stack:** Astro 7 (static + SSR endpoints) · React islands · Tailwind 4 ·
Cloudflare Workers · D1 · Resend · Shopify (headless, Storefront API)

---

## Why it's built this way

**French is the default locale and lives at `/`.** Quebec's Charter of the French
Language requires the French version to be available on terms at least as
favourable as any other language. `/fr` behind an English root would not satisfy
that. English is at `/en/`.

**Every user-facing string is in `src/i18n/ui.ts`, typed by `Dict`.** A missing
French key is a type error, because a partial French site is a compliance
problem rather than a cosmetic one.

**Consent is recorded, not assumed.** CASL requires express consent and puts the
burden of proof on the sender. `subscribers` stores the verbatim wording shown,
its version, timestamp, IP and user agent. Never drop those columns, and never
backfill `consent_version`.

**Commerce sits behind the storefront seam in `src/lib/commerce/index.ts`.**
Shopify is the only implementation (`src/lib/commerce/shopify.ts`), reached
through `getLiveProduct`/`readCart`/`mutateCart`. A future provider swap means
a new `StorefrontSource` implementation and a one-line change in that file.
Nothing under `src/pages` imports a provider directly.

---

## Setup

```bash
npm install
cp .dev.vars.example .dev.vars   # fill in secrets

npm run db:create                # copy the returned database_id into wrangler.toml
npm run db:migrate:local
npm run dev
```

Without `RESEND_API_KEY` the confirmation email is logged to the console with the
confirm URL, and the signup endpoint returns `email_failed` — the row is still
written, so paste the logged URL to finish the double opt-in locally.

Without `SHOPIFY_STOREFRONT_TOKEN` there is no price and no buy band, founder
preview included: the product page's price and sold-out states come from the
Shopify Storefront API and nowhere else. The store it reads is
`SHOPIFY_STORE_DOMAIN` in `wrangler.toml`'s `[vars]` — a var, not a secret,
since it is public on any storefront URL and shipping it with the code is what
keeps it from going missing on a deployed version. Its variant SKUs have to
match `src/lib/catalogue.ts` — the SKU is the join key. `npm run shopify:check` runs that read and prints why
there is or isn't a price: it catches a refused token, products not published
to the token's sales channel, and SKUs that don't match, all of which otherwise
render as an ordinary pre-drop page. In a browser, the response headers say the
same thing: `Cache-Control: private, no-store` means the preview cookie is live,
and `X-Storefront: no-domain | no-token | unreachable | no-match` appears only
when commerce was on and no price came back — `unreachable` carries the reason
with it (`unreachable;status=401` is the token, `;status=404` the domain).

## Deploy

```bash
wrangler kv namespace create SESSION   # adapter expects a SESSION binding
wrangler secret put RESEND_API_KEY
wrangler secret put SENDER_ADDRESS
wrangler secret put SHOPIFY_STOREFRONT_TOKEN
npm run db:migrate:remote
npm run deploy
```

Then point DNS at the Worker. **Adding the web records does not touch MX** —
`nuageathletics.com` mail runs on Zoho (Canadian data centre) and is independent.
SPF, DKIM and DMARC for everything that sends as the domain (Zoho, Resend,
Shopify) are in `docs/email-authentication.md`.

## Commands

| | |
|---|---|
| `npm run dev` | local dev server |
| `npm run check` | `tsc --noEmit` |
| `npm run build` | production build |
| `npm run db:subscribers` | subscriber counts by status + recent rows from remote D1 (`-- --local`, `--status`, `--csv <path outside the repo>`) |
| `npm run broadcast` | send a one-off email to confirmed subscribers (`-- <file> --dry-run` first, `--local` to test against local D1) |
| `npm run shopify:check` | ask the Storefront API what the site asks it, and print why the product page has a price or hasn't |
| `npm run email:preview` | render every outbound email to `tmp/email-preview/` for eyeballing, no Resend account needed |
| `npm run email:wordmark` | regenerate `public/img/wordmark-email.png` from `public/logo-nuage.svg` |
| `npm run shopify:notifications` | generate `shopify/notifications/*.liquid` from `shopify/src/` (`-- --check` in CI, `-- --preview` to eyeball) |
| `npm run shopify:print` | generate `shopify/print/*.liquid` from `shopify/src/print/` — the packing slip (`-- --check`, `-- --preview`) |
| `npm run print:wordmark` | regenerate `public/img/wordmark-print.png` — the ink-on-paper mark for the packing slip |

`astro check` is currently unusable: TypeScript 7 dropped the programmatic API the
Astro language server needs. `tsc --noEmit` covers the same ground for now.

---

## Layout

```
src/
├── i18n/          config, route table, all UI strings
├── layouts/       Base.astro (html shell, header, footer)
├── components/    Seo, LocaleSwitcher, SignupForm (React island)
├── lib/
│   ├── consent.ts CASL consent version + sender identity
│   ├── db.ts      D1 queries
│   ├── email.ts   Resend double opt-in
│   └── commerce/  storefront seam + Shopify impl
└── pages/
    ├── *.astro    French routes at root
    ├── en/        English routes
    └── api/       subscribe, confirm, unsubscribe (prerender = false)
```

---

## Before launch / before selling

The launch and selling checklist lives in one place, not two: see
[#44](https://github.com/victortrinh/nuage-athletics/issues/44). See also
`CONTEXT.md` and `docs/adr/` for the decisions behind it.
