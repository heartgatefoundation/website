# Heart Gate Foundation: Redesign Plan

**Date:** 14 September 2026
**Status:** Awaiting approval before build

---

## 1. Design principles

1. **Applicant first.** Every layout decision starts with the question: can a person on a mid-range Android phone, on metered 3G data, with limited English, find out if they are eligible and register their interest in under 90 seconds?
2. **Earned trust, not claimed trust.** The foundation is one month old. The site earns credibility by showing governance documents, named trustees and a dated commitment to publish every activity. It does not borrow credibility through stock imagery or vague claims.
3. **The gate opens.** The logo depicts hands forming a heart that is also an open gate. The visual language echoes this: open space, clear paths, nothing hidden. The site invites people in rather than performing at them.
4. **Lagos, not London.** The palette, texture and voice come from the foundation's own context: Lagos, Nigerian community life, the specific texture of a neighbourhood where people know each other. Not from a generic international development template.
5. **Quiet confidence.** One bold element carries the identity. Everything else stays calm and readable. The bold element is the teal-and-magenta mark of the logo, used at the top of each page and nowhere else.

---

## 2. Colour tokens

Derived from the tentative logo, which uses magenta (people/heart) and teal (hands/growth).

| Token | Hex | Role | WCAG on white |
|---|---|---|---|
| `--teal` | `#008476` | Primary. Headings, primary buttons, links, trust signals. From logo. | 4.7:1 (AA body) |
| `--teal-dark` | `#006459` | Hover states, footer background. | 6.9:1 (AAA) |
| `--magenta` | `#BE4A93` | Accent. Highlight tags, secondary actions. From logo. Used sparingly. | 4.5:1 (AA large text) |
| `--magenta-dark` | `#9A3B77` | Magenta hover state. | 6.0:1 (AA body) |
| `--ink` | `#1A1A2E` | Body text. | 16.3:1 (AAA) |
| `--stone` | `#57534E` | Secondary text, captions, metadata. | 7.1:1 (AAA) |
| `--white` | `#FFFFFF` | Page background, cards, header, input backgrounds. | n/a |
| `--border` | `#E0DDD8` | Dividers, card edges. | n/a |

**Notes on contrast:** The primary teal (#008476) passes AA at 4.7:1 for body text on white. For smaller text where this is tight, `--teal-dark` (#006459) is used instead. The magenta (#BE4A93) at 4.5:1 passes AA for large text (buttons, headings, tags) but not for small body copy; it is only used on elements at 18px+ or bold 14px+.

**Rejected:** The current garnet (#7B2D3B) has no connection to the logo. It is replaced entirely by the teal/magenta pair. Teal leads; magenta accents.

---

## 3. Typography

**Primary:** `IBM Plex Sans` (variable, self-hosted)
- Chosen because: renders well on low-end Android, has a distinctive humanist character that is clearly not the system default, and the "Plex" name nods to the foundation's connecting/bridging role. Variable font file keeps weight at one HTTP request.
- Weights: 400 (body), 600 (emphasis), 700 (headings)
- Fallback stack: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans', sans-serif`
- Note: `Noto Sans` is the Android system font. It is the primary fallback for users whose devices do not load the web font.

**Display (headings only):** `IBM Plex Serif` (variable, self-hosted)
- Used only for h1 and section titles. Provides the distinction the brief requires between two families.
- Fallback: `Georgia, 'Times New Roman', serif`

**Type scale (mobile first):**

| Role | Size | Weight | Family |
|---|---|---|---|
| h1 | 1.75rem / 2.25rem (desktop) | 700 | Plex Serif |
| h2 (section title) | 1.35rem / 1.5rem | 700 | Plex Serif |
| h3 | 1.1rem | 700 | Plex Sans |
| Body | 1rem (16px) | 400 | Plex Sans |
| Small / captions | 0.875rem | 400 | Plex Sans |
| Button text | 0.875rem | 600 | Plex Sans |

**Rejected:** Georgia for headings (the current choice, too generic), system-only fonts (brief asks for a distinct identity), Google Fonts CDN (privacy, extra DNS lookup, blocked on some Nigerian networks).

---

## 4. Layout: ASCII wireframes

### Home page

```
+--------------------------------------------------+
| [LOGO]  Apply for support  Get involved  About    |
|                    Our work  [Apply for support]  |
+--------------------------------------------------+
| HERO                                              |
| "If you need health insurance, help starting a    |
|  business, food support or school fees, we may    |
|  be able to help. Tap below to check."            |
|                                                   |
|  [ Apply for support ]          (primary btn)     |
|  [ I want to volunteer ]        (secondary btn)   |
+--------------------------------------------------+
| TRUST BAR (single row)                            |
| Registered charity: RC 9772451                    |
+--------------------------------------------------+
| FOUR PROGRAMMES (2x2 grid, stack on mobile)       |
| Each card: icon + name + one sentence + link      |
| Health Access  |  Livelihood Support               |
| Food Relief    |  Education Grants                 |
+--------------------------------------------------+
| WHERE WE OPERATE                                  |
| Left: small static Nigeria outline, Lagos marked  |
| Right: "Registered nationwide. Currently based in |
|  Lagos. We will publish our work state by state   |
|  as programmes begin."                            |
| (Full interactive map linked from "View map")     |
+--------------------------------------------------+
| GET INVOLVED CTA                                  |
| "Whether you need support or want to give your    |
|  time, there is a clear path for you."            |
|  [ Apply for support ]  [ Volunteer ]  [ Donate ] |
+--------------------------------------------------+
| FOOTER                                            |
| Contact (phone with name/role, email, WhatsApp)   |
| Quick links  |  Governance  |  Accountability     |
| "Every completed activity will be published with  |
|  date, location and cost."                        |
+--------------------------------------------------+
```

**Serves:** Applicants (hero, programme cards, "check if eligible"), Donors (trust bar, governance links), Volunteers (secondary CTA).

### Programme page (e.g. Health Access)

```
+--------------------------------------------------+
| BREADCRUMB: Home > Get help > Health Access       |
+--------------------------------------------------+
| PROGRAMME HEADER                                  |
| "Health Access"                                   |
| Constitutional object quoted in full, italic      |
+--------------------------------------------------+
| WHO THIS IS FOR                                   |
| Plain-language eligibility in 3-4 short sentences |
+--------------------------------------------------+
| WHAT YOU NEED TO PROVIDE                          |
| Bullet list. Documents not required to start.     |
+--------------------------------------------------+
| WHAT HAPPENS AFTER YOU REGISTER                   |
| Step 1, 2, 3 with expected timeline              |
+--------------------------------------------------+
| [ Register your interest ]  (primary btn)         |
| Or call: [phone number when available]            |
+--------------------------------------------------+
| STATUS                                            |
| "This programme is being set up. Registration of  |
|  interest is open. We will contact you when       |
|  applications open."                              |
+--------------------------------------------------+
| PRIVACY                                           |
| "Your information is stored securely and used     |
|  only to assess eligibility. Read our privacy     |
|  notice."                                         |
+--------------------------------------------------+
```

**Serves:** Applicants. This is the single most important page type.

### Impact ledger

```
+--------------------------------------------------+
| PAGE HEADER: "Our work"                           |
| "Every completed activity is published here."     |
+--------------------------------------------------+
| COMMITMENT BLOCK (replaces empty state)           |
| "The Heart Gate Empowerment Foundation was        |
|  incorporated on 13 August 2026. Our first        |
|  programmes are being set up.                     |
|                                                   |
|  When activities begin, each one will appear here |
|  with: date, location, programme, number of       |
|  people reached, cost in naira, and a link to     |
|  evidence. The first entry is expected by          |
|  [DATE - need from you].                          |
|                                                   |
|  This is what the ledger will look like:"         |
+--------------------------------------------------+
| EXAMPLE ROW (clearly marked "Example format")     |
| Date | Programme | Location | Description |       |
| Beneficiaries | Cost (N) | Evidence              |
| 2026-xx-xx | Food Relief | Mafoluku, Lagos |     |
| Distributed food parcels to 50 households |       |
| 50 | N250,000 | [View]                            |
+--------------------------------------------------+
| NEWS / ACTIVITY LOG (below ledger)                |
| Date-stamped entries from news.json               |
+--------------------------------------------------+
```

**Serves:** Donors/regulators (accountability), Applicants (proof of activity).

---

## 5. Information architecture (revised)

```
Home
Get help                    <- primary nav item, styled distinctly
  /get-help/health-access
  /get-help/livelihood-support
  /get-help/food-relief
  /get-help/education-grants
Get involved
  /get-involved/volunteer
  /get-involved/donate
About
  /about                    <- who we are, trustees
  /about#governance         <- transparency block, documents
Our work                    <- ledger + news combined
Contact                     <- dedicated page with all channels
Privacy                     <- NDPA-aligned privacy notice
```

Since this is a static site with no build step, actual file paths will be flat HTML files. The logical hierarchy above maps to:

```
index.html
apply.html                 <- applicant landing with all four programmes
health-access.html
livelihood-support.html
food-relief.html
education-grants.html
volunteer.html
donate.html
about.html
our-work.html              <- replaces impact.html + news.html
contact.html               <- new
privacy.html               <- new
```

**Change from current:** "Apply for support" remains the primary CTA. It is dignified and clear. "Get involved" becomes the umbrella for volunteering and donating.

---

## 6. Non-negotiable fixes: plan

| Issue | Fix | Status |
|---|---|---|
| Dead `#` links on forms | Build real multi-step forms. Backend: propose two options (see section 8). | Plan ready, awaiting backend choice |
| Gmail as contact | Replaced with info@heartgatefoundation.org.ng | Done |
| Developer plumbing visible | Remove noscript references to config.json and impact.json. Replace with plain-language fallbacks. | Will fix in build |
| No donation path | New donate.html with bank transfer details (when available), Paystack/Flutterwave link, and diaspora option | Waiting on bank details |
| Three competing programme descriptions | Single source of truth in content/programmes.json, rendered on all pages | Will fix in build |
| Literal `--` in volunteer list | Not found in current code (may have been fixed), but will audit all copy | Audit complete, none found |
| No privacy notice | New privacy.html aligned to NDPA 2023 | Will create in build |
| "opportunity" singular | Change to "opportunities" in hero and title | Will fix in build |

---

## 7. The hero: replacement

**Current:** "Opening paths to health, education and opportunity in Nigeria" + rotating African proverbs.

**Proposed:** A single direct sentence that tells an applicant they are in the right place.

> "If you need health insurance, help starting a business, food support or help with school fees, we may be able to help."

Below that, one line of context:

> "Heart Gate Foundation is a registered charity in Lagos, setting up programmes in four areas."

Then the primary action:

> [ Check if you are eligible ]

**Why:** The current hero talks about the foundation. The proposed hero talks to the visitor. An applicant reading "help with school fees" immediately knows this is relevant to them. The proverbs, while pleasant, delay this recognition.

**Language:** English only. Nigeria has too many dialects to prioritise one without excluding others. Plain, simple English serves the widest audience.

---

## 8. Form backend: two options

### Option A: Formspree (static-friendly)

- **How it works:** HTML forms POST to formspree.io endpoint. Submissions forwarded to email and viewable in Formspree dashboard. Can also push to Google Sheets via Zapier.
- **Cost:** Free for 50 submissions/month. $10/month for 1,000.
- **Data residency:** US servers. May require disclosure under NDPA.
- **Pros:** Zero backend code. Works with static hosting. Set up in minutes.
- **Cons:** Data leaves Nigeria. Monthly limit on free plan. No reference number generation without custom code.

### Option B: Google Forms + Google Sheets

- **How it works:** Each programme gets a Google Form. Forms embedded or linked from the site. Responses go to Google Sheets automatically. Reference numbers via a simple Apps Script.
- **Cost:** Free with Google Workspace (which you will have via Google for Nonprofits).
- **Data residency:** Google's servers (international, but Google has NDPA-relevant data processing agreements).
- **Pros:** Truly free. Familiar interface for trustees. Automatic spreadsheet. Can add email confirmations via Apps Script.
- **Cons:** The Google Form UI does not match the site's design. Linking out to a Google Form breaks the visual flow. Embedding via iframe is possible but heavy.

### My recommendation

Start with **Option B (Google Forms)** for three reasons:
1. You will have Google Workspace free through Google for Nonprofits.
2. Trustees can view and manage responses without technical skill.
3. It works immediately with no infrastructure.

Use styled link buttons on the site that open the Google Forms. When you have capacity for a better experience, migrate to custom forms with a serverless backend (Cloudflare Workers or a simple Apps Script web app).

---

## 9. The Nigeria map: decision

The brief says to either demote the map or make it earn its place. Given that:
- Only Lagos is currently active
- The map is ~15KB of SVG inline on the homepage
- It encodes no meaningful information yet

**Decision:** Demote to a small static locator on the About page. On the homepage, replace with a single sentence: "Registered nationwide, currently operating from Lagos." The full interactive map remains in the codebase and returns to the homepage when there are at least three active states to show.

---

## 10. Data cost budget

| Page | Target | Breakdown |
|---|---|---|
| Home | < 150 KB | HTML ~15KB, critical CSS ~5KB, font subset ~30KB, logo ~8KB, inline SVG locator ~2KB, JS ~10KB, async CSS ~12KB = ~82KB |
| Programme page | < 80 KB | HTML ~8KB, critical CSS ~5KB, font (cached) 0KB, JS ~5KB = ~18KB (cached visit) |
| Get help | < 80 KB | HTML ~10KB, critical CSS ~5KB = ~15KB (cached visit) |

Fonts are the largest cost. I will subset IBM Plex to Latin Extended (covers Yoruba diacritics) and serve as WOFF2 variable. Expected: ~25-30KB per family, ~50-60KB total for both. Cached after first page load.

---

## 11. What I revised and why (self-critique)

1. **I initially considered keeping the garnet palette.** Rejected because the logo uses teal and magenta. A site whose colours contradict its own logo undermines trust.

2. **I initially planned to keep the interactive map on the homepage.** Demoted because it violates the brief's data-cost target and provides no real information with only one active state. It becomes decoration, and decoration that costs 15KB is not justified for a 3G audience.

3. **I considered using only system fonts.** Rejected because the brief specifically asks for a distinct identity. System fonts make the site indistinguishable from any other static page. IBM Plex at ~50KB is an acceptable cost for a recognisable voice.

4. **I considered a dark-teal header background.** Rejected because the "what to avoid" list flags near-black backgrounds, and a dark header on a cream page creates unnecessary contrast. White header with teal text is calmer and more accessible.

5. **I considered building custom forms immediately.** Deferred in favour of Google Forms because the foundation is one month old and the operational priority is "working today" over "beautiful tomorrow". Custom forms can come in a second iteration.

---

## 12. Outstanding questions for you

1. **First ledger entry date:** The commitment block says "The first entry is expected by [DATE]." What month should I target?

2. **WhatsApp number:** When you have the dedicated foundation line, what number should wa.me links use?

3. **Bank details for donate page:** I will build the page structure now with a placeholder. When you have the corporate account, I drop in the details.

---

## 13. Decisions already made (not waiting for approval)

- Replace all `@gmail.com` references: **done**
- Grammar fix "opportunity" to "opportunities": **will do in build**
- Remove developer-facing noscript text: **will do in build**
- Privacy notice: **will draft in build**
- Service worker for offline caching: **will add in build**
- Accessible hamburger menu (real button, aria-expanded, focus trap): **will fix in build**

---

## Next step

Review this plan. Mark anything you want changed. Once you approve, I build.
