# graphmind.ai redesign — research and proposal

> Status: phases 0–2 and the hero demo built 2026-11-14 (see CHANGELOG "graphmind.ai, redesigned");
> phase 3 (GitHub sign-in, pick-one onboarding) and the motion polish pass remain. Originally: Goal: more visitors sign up **and try a
> product**, without the page getting harder to read as products are added.

---

## 1. The current page, measured

| Measure | Now | Why it matters |
|---|---|---|
| Words in `<main>` | 719 | Every section asks to be read; nothing is skippable by design |
| Sections | 9 | Hero, strip, 5 product sections, stack, closing |
| CTA-styled links | 9 (6 go to `/signup`) | Repetition is fine; *competing* CTAs are not (try, install, docs, builder guide, sign in) |
| Product names before the first clip | 4 (notice bar + nav: Debugger, Builder, Circuit, Jack) | Visitors meet our org chart before they meet the value |
| Bullet ticks | 15 | Three per section × five sections reads as a spec sheet |
| Clip lengths | 17–28 s | Muted loops are usually advised at 8–15 s (up to ~30 s for a hero) |
| Interactive moments | 0 (one link to `/try`) | We own a real in-browser debugger and only link to it |
| Sign-up methods | email + password | Developer audiences overwhelmingly use GitHub sign-in |
| Conversion measurement | page views (Vercel Insights) | We cannot see where visitors drop between homepage → sign-up → first use |

**The "generic AI design" feeling is specific and countable.** Our page has most of the tells the
2026 write-ups list: Inter with no typographic decision behind it; a mono uppercase eyebrow above a
huge tight headline; a soft radial glow behind the hero; a centered hero over a row of rounded
cards; tag pills; a check-mark list per section; a dark page with mid-grey body text. Individually
each is fine; together they are the default output.

## 2. What the research suggests

Our reading of public 2026 write-ups on SaaS and developer-tool landing pages, interactive demos,
product video, social sign-in and motion accessibility, summarised in our own words. Most come
from vendors in those markets, so treat these as directions, not proof.

1. **Let visitors use the product, ungated, on the homepage.** Hands-on demos consistently do
   better than video, and for developer tools a working playground is the biggest lever. A "try
   it" action beats "sign up" as the first call to action.
2. **One primary action.** Every extra option takes attention from the main path. Keep docs in
   the nav.
3. **Progressive disclosure for multi-product sites:** overview first, mechanics next, specs
   later; group by what the visitor gets, not by product team. A page that shows everything at
   once only works for an audience that came to read. Ours arrives from "debug my agent".
4. **Show what using it feels like.** The strongest developer homepages are mostly the product
   itself: you understand the workflow by the end of the hero.
5. **Short loops.** Muted autoplay clips of about 8–15 s (up to ~30 s for a hero), with the
   product on screen within the first 2–3 s; viewers drop off quickly past 30 s.
6. **GitHub sign-in for developer products.** Developers pick it when it is offered, and hiding
   social sign-in behind "other ways" loses sign-ups. Caveat: GitHub's email-verified flag isn't
   always reliable — matters for account linking.
7. **The animation platform is ready.** CSS scroll-driven animations (`animation-timeline: view()`
   / `scroll()`) became Baseline on 2026-10-27 with Firefox 159 (Chrome 115+, Safari 26+): scroll
   storytelling without a JS animation library, on the compositor. Same-document View Transitions
   are Baseline (Firefox 144+); cross-document ones are not (no Firefox yet).
8. **Motion accessibility is a requirement, not polish.** WCAG 2.2.2 (Level A): anything that
   moves automatically for more than 5 s next to other content needs a visible pause/stop.
   `prefers-reduced-motion` is required good practice on top of that, not instead of it.
9. **Small traffic means don't A/B micro-details.** Without large volumes, micro-optimizations
   won't reach significance. Measure the funnel; change big things.

## 3. Recommendation in one paragraph

Turn the homepage into **one story told on our own visual language — the execution graph** — and
let the visitor **perform the core action themselves in the first screen**: a real, embedded,
ungated debugger run that pauses on a failure and asks them to click *Inject*. Everything else on
the page is that same graph continuing down the page, one node per stage of an agent's life
(**Build → Debug → Test → Run → Connect**), each revealed by scroll, each with one short loop and
one sentence. Product names become labels on those nodes, not the headline. One primary CTA
everywhere ("Start free — sign in with GitHub"), one secondary (the live demo), docs in the nav.
After sign-up, land people in a hub with something already running, so the first minute is use,
not setup.

## 4. Information architecture

Organise by what the visitor wants to do, not by product. Five stages, three shown in full above
the fold of attention, two compressed:

```
┌ nav: GraphMind · Product ▾ · Docs · GitHub ★ · Sign in · [Start free]
│
├ 1. HERO — "Your agent just failed. Fix it while it's still running."
│     ┌──────────────────────────────────────────────┐
│     │ LIVE EMBEDDED DEBUGGER (the real /try run)   │  ← the visitor clicks Inject
│     │ graph builds → holds on currencyConvert → ⏸  │    a coach-mark points at it
│     └──────────────────────────────────────────────┘
│     [Start free — GitHub]   or  npx graphmind-ai demo
│
├ 2. THE GRAPH CONTINUES (scroll-driven) — one spine, five nodes
│     ● Build    draw an agent, get the code          (loop 10 s)
│     ● Debug    you just did this ↑                  (no media — callback to the hero)
│     ● Test     every run replays as a test          (terminal + verdict, animated)
│     ● Run      Circuit: workflows that wait for you (loop 12 s)
│     ● Connect  Jack: your API in Claude             (loop 12 s)
│       each node: label, one sentence, one loop, "Open in your account →"
│
├ 3. PROOF — works with your stack (logos/chips) · open source, MIT · local-first, in one row
│
├ 4. ONE ACCOUNT — the hub screenshot, "Everything included while in early access"
│
└ 5. CLOSING — the same primary CTA + the npx command. Release notes form moves to the footer.
```

Target: **≤ 300 words** in `<main>` (from 719), **1 primary + 1 secondary CTA** repeated, no
bullet lists above the fold, every product reachable from the "Product" nav menu for people who
already know what they want.

## 5. Visual direction (leaving the defaults on purpose)

- **Motif: the page is a graph.** A 1px edge runs down the page from the hero's run into each
  stage; stage markers are node cards using the debugger's own states — idle, **live** (green
  pulse), **held** (amber), done. This replaces the radial glow, the pills and the check lists, and
  it is something only we can credibly use.
- **Typography decided, not defaulted:** a display grotesk with character for headlines (e.g.
  *Geist*, *Söhne* or *Neue Montreal*-class; self-hosted, one weight pair) + the mono we already
  use for anything that is data or code. Body stays a quiet sans. No mono uppercase eyebrows.
- **Colour has meaning:** green = live, amber = held/needs a human, red = error — the product's
  semantics, used sparingly. Body text contrast raised (no mid-grey body text on near-black).
- **Product UI is the texture.** Hairline borders, small radii, no ornament: precision over
  decoration.
- **Fewer, larger media.** One hero embed, three loops; no five-card strip.

## 6. Animation system

One small, dependency-free system with three layers, all honouring `prefers-reduced-motion` and
each with a visible pause where it runs > 5 s (WCAG 2.2.2):

| Layer | Technique | Used for |
|---|---|---|
| **Scroll** | CSS `animation-timeline: view()` / `scroll()` inside `@supports`, static fallback | The spine drawing itself (`stroke-dashoffset`), nodes turning idle → live as they enter, media sliding in |
| **State** | A ~60-line JS state machine (`idle → live → held → done`) driving `data-state` attributes; CSS transitions do the rest | Stage nodes mirroring the hero run ("held" pulses while the visitor hasn't clicked Inject) |
| **Media** | IntersectionObserver play/pause (exists today) + new 8–15 s cuts | The loops; poster under reduced motion |

Rules: animate only `transform`/`opacity`/`stroke-dashoffset`; nothing animates before content is
readable; total motion budget ≤ 1 s per scroll step; no parallax on text.

## 7. The hero demo (the biggest single lever)

- Embed the real viewer's fixture run (the one `graphmind.ai/try/?fixture=1` already serves) in
  an `<iframe>` on the same origin, lazy-loaded; poster + "Play the demo" on mobile and when
  JS/iframes fail.
- Add a **coach-mark mode** to the viewer (`?fixture=1&tour=1`): when the run holds, a single
  tooltip — "This call failed. Click **Inject** to hand it the right answer" — then, on
  completion, a `postMessage` to the page so the homepage shows "You just debugged an agent.
  Do this with yours → **Start free**".
- **To verify before building:** the `/try` deployment must allow same-origin framing
  (`frame-ancestors 'self'`); the fixture viewer at narrow widths.

## 8. Sign-up and the first minute after it

- **GitHub sign-in** on the sign-up page, first and prominent; email/password stays.
  (`@graphmind-ai/accounts` gains an OAuth provider; requires a GitHub OAuth app per environment.
  Link accounts by verified email only.)
- **Pick-one onboarding** on first hub visit: three cards ("Debug an agent", "Run a workflow",
  "Put my API in Claude"), each opening its product with **sample data already loaded** — the
  Circuit onboarding run paused at its error; Jack with the Acme Tasks spec imported. Empty
  dashboards are where trials die.
- Carry intent through: the homepage CTA under a stage passes `?start=circuit|jack|debug` so the
  hub opens the right card after sign-up.

## 9. Measuring it

Add a first-party, privacy-respecting events endpoint (same pattern as the CLI telemetry
function: no cookies, no PII, anonymous session id) with eight events:

`home_view` · `demo_start` · `demo_inject` (the aha) · `cta_click{where}` · `signup_view` ·
`signup_done{method}` · `product_open{which}` · `activated{which}` (first run fixed in Circuit,
first deploy in Jack)

Read it as a funnel weekly. With our traffic, compare before/after over 2–4 weeks rather than
A/B testing details.

## 10. Plan

| Phase | Ships | Size |
|---|---|---|
| **0. Measure** | Events endpoint + the eight events on today's page | S — do first, to have a baseline |
| **1. Hero demo** | Coach-mark mode in the viewer, embedded hero, `postMessage` CTA, mobile fallback | M |
| **2. Page rebuild** | New IA, graph spine, typography, ≤ 300 words, 8–15 s re-cuts via `pnpm media` | M |
| **3. Sign-up + first minute** | GitHub OAuth, pick-one onboarding, seeded sample data, intent carry-through | M–L |
| **4. Polish** | Scroll-driven spine, state machine, motion audit, reduced-motion pass, Lighthouse ≥ 95 | S |

Decisions needed: (a) the headline direction (problem-first "Your agent just failed…" vs
product-first "The debugger for AI agents"); (b) typeface (licence/self-hosting); (c) GitHub OAuth
now or after the page; (d) whether the hero may embed the live viewer (it adds ~1 MB of JS, lazy).
