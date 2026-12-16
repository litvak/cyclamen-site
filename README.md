# Cyclamen Studio — marketing site

Seven static pages, no build step, no JavaScript. `style.css` is shared.

Fonts are self-hosted in `fonts/` (Outfit for headings, Inter for
body, Fraunces only for the brand wordmark), so pages make no third-party
requests. All are SIL Open Font License; the license texts sit next to the files.

Every page repeats the same site header (brand + nav) and footer markup. With
no build step there is no include mechanism, so change all seven together.
Artwork lives in `images/`: `flat-peaks.jpg` (game page), `flat-peaks-card.jpg`
(home page card) and `flat-peaks-og.jpg` (1200&times;630 social preview).

| Page | Purpose |
|------|---------|
| `index.html` | Studio landing page — the root of cyclamen-games.com |
| `flat-peaks.html` | The Flat Peaks game page |
| `privacy.html` | **Required by Google Play.** This is the URL that goes in Play Console → App content → Privacy policy |
| `terms.html` | Terms of use |
| `licenses.html` | Open-source attributions for the libraries Flat Peaks ships with (Phaser, Capacitor, Sentry SDK) |
| `support.html` | Support contact + FAQ. The email here must match the Play Console support email |
| `wishlist.html` | Chapter wishlist sign-up, served at `/wishlist`. The game's "Join Wishlist" link (`CHAPTER_WISHLIST_URL` in FP-Game's `src/data/chapterSales.ts`) points here, so keep the path stable |

The game itself links to `privacy.html`, `terms.html`, and `licenses.html` from
its in-app Settings screen (see `SettingsModal` in the
[FP-Game](https://github.com/litvak/fp-game) repo) — keep these three page
paths stable, since that's a hardcoded URL on the other side.

## Deploying to Cloudflare Pages

Connect this repository in the Cloudflare dashboard (Workers & Pages → Create → Pages → Connect to Git), then:

| Setting | Value |
|---------|-------|
| Framework preset | None |
| Build command | *(leave empty)* |
| Build output directory | `/` |

Add the custom domain under the project's **Custom domains** tab. Cloudflare issues the TLS certificate automatically.

## The support mailbox

Every page links `support@cyclamen-games.com`, and Google Play requires a working
support address on the store listing. It is live via Cloudflare Email Routing
(dashboard → the domain → **Email** → **Email Routing**), which forwards it to a
personal inbox. Change the destination there; the MX records it adds must stay in
place or the address starts bouncing.

## The chapter wishlist (Buttondown)

`wishlist.html` posts a plain HTML form (no script, no embed) to
[Buttondown](https://buttondown.com), which handles double opt-in, the welcome
email, unsubscribe links and spam filtering. Nothing on the site stores emails.

Before deploying:

1. Create the Buttondown newsletter and replace `YOUR-BUTTONDOWN-USERNAME` in
   the form's `action` in `wishlist.html` with its username.
2. In Buttondown, keep double opt-in on and write the confirmation and welcome
   emails. Sign-ups are tagged `flat-peaks-wishlist`.
3. `privacy.html` ("Chapter wishlist" section) names Buttondown as the
   processor and says it measures opens and clicks. If you switch tracking
   off, or move the list to another service, update that section first.
4. The policy also promises that unconfirmed sign-ups are deleted at least
   every 30 days: clear the "unactivated" subscribers in Buttondown monthly.

## Keeping the privacy policy honest

`privacy.html` now describes the optional, opt-out crash reporting the game
ships with (see its "Crash and error reporting" section) rather than asserting
that nothing is ever collected — the in-game Settings screen has a visible
"Crash reports" toggle regardless of whether a given build's `SENTRY_DSN` is
set, so the policy has to hold either way.

What still depends on the actual build is the **Play Data Safety declaration**:
if `SENTRY_DSN` is set as a repository secret in the game repo, the shipped
build reports crashes remotely, and the Data Safety form must declare crash
logs / diagnostics collection (see `docs/Telemetry.md` and
`docs/todo/PlayStoreDeploymentChecklist.md` §6 in the
[FP-Game](https://github.com/litvak/fp-game) repo) before that build goes out.
If it's ever unset again, update the declaration back.

---
*Cloudflare Pages deployment test — 2026-09-27*
