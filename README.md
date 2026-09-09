# The Heart Gate Empowerment Foundation - Website

Static website for The Heart Gate Empowerment Foundation (RC 9772451), a registered Nigerian charity working in health, education, poverty alleviation and community development.

## Quick start

Open `index.html` in a browser. No build step, no server required. For local development with JSON loading, use any static file server:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Site structure

```
index.html              Home page
about.html              About us + transparency block
programmes.html         Four programme descriptions
get-involved.html       Eligibility panels + volunteer section
impact.html             Impact ledger (reads content/impact.json)
news.html               News / activity log (reads content/news.json)
donate.html             Donation page (NOT linked from nav)
css/style.css           Full stylesheet
content/
  config.json           Site configuration + programme data
  impact.json           Impact ledger entries (currently empty)
  news.json             News entries
documents/              Governance documents (PDFs)
```

## Editorial policy (standing rule)

All photography, writing and content on this site must follow the **Dignity Rule**:

- Show the people we work with as **capable people facing hard circumstances**, never as objects of pity.
- No close-ups of distress. No children's faces without consent.
- Suffering is never used as a sales tool.
- Captions name the programme and place, not the person's misfortune.
- Every volunteer, contributor or editor must follow this rule. If in doubt, leave the image or phrase out.

### Specificity rule

- Never use abstract filler like "transforming lives across Nigeria" or "making a difference".
- Every claim states a concrete thing: what we do, where, for whom, under which programme.
- Where we have no numbers yet, say what the programme will do and what we will publish. Never invent a figure.

## How to update content

### Adding a news entry

Edit `content/news.json`. Add an entry at the end of the array:

```json
{
  "date": "2026-10-15",
  "title": "Short descriptive title",
  "body": "What happened, where, and what it means. Be specific.",
  "location": "Lagos",
  "programme": "Health Access"
}
```

The `programme` field must match one of: `Health Access`, `Livelihood Support`, `Food Relief`, `Education Grants`, or `null` for general news.

**Post something monthly, even if short.** A stale news page damages trust more than a sparse one.

### Adding an impact entry

Edit `content/impact.json`. Add an entry:

```json
{
  "date": "2026-10-15",
  "programme": "Food Relief",
  "state": "Lagos",
  "location": "Mafoluku, Lagos",
  "description": "Distributed food parcels to 50 households",
  "beneficiaries_reached": 50,
  "amount_naira": 250000,
  "evidence": "documents/food-relief-oct-2026.pdf"
}
```

The `state` field must match a Nigerian state name exactly (e.g. "Lagos", "Ogun", "FCT"). This powers the interactive map on the home page - states with impact entries are automatically highlighted.

Every completed activity must be published here with date, location and cost. No exceptions.

### Connecting Google Forms

Search the HTML files for `data-form-url=""`. Replace the empty string with your Google Form URL and update the corresponding `href="#"` to point to the same URL.

### Enabling donations

Before flipping the switch, you must have:

1. A **corporate bank account** in the Foundation's name
2. A **stated policy** on how donated funds are used
3. The **impact ledger** (`content/impact.json`) carrying real entries showing completed work

When ready:

1. Set up a Paystack or Flutterwave payment link (hosted, no JS SDK needed)
2. Edit `content/config.json`:
   - Set `"DONATE_ENABLED": true`
   - Set `"PAYMENT_LINK": "https://paystack.com/pay/your-link"` (or Flutterwave equivalent)
3. Add a "Donate" link to the nav on each HTML page

Do NOT hardcode bank account numbers in the repository.

## Technical notes

- **Zero external requests.** No third-party CSS, JS, fonts, maps, analytics, or tracking. All assets are self-hosted. System fonts are used (no font files needed).
- **Works without JavaScript.** JSON-driven sections (impact ledger, news, programme cards) show a visible fallback message with a link to the raw data when JS is disabled.
- **Mobile-first.** Designed for 360px+ screens. Navigation uses a CSS-only toggle (checkbox hack) that works without JS.
- **Performance target:** Full render under 2 seconds on a throttled 3G connection. Critical CSS is inlined in each page's `<head>`. The external stylesheet loads asynchronously.
- **No build step.** Edit HTML/CSS/JSON directly. No npm, no bundler, no preprocessor.

## Governance documents

The `/documents/` directory contains:
- CAC Certificate of Incorporation
- Constitution
- Pre-incorporation newspaper publications (BusinessNews, Standard Times)
- Logo proposal (interim, not final)

Do not commit sensitive documents (TIN records, personal financial records) to this repository.

## Checklist for future updates

- [ ] Replace interim logo with final design
- [ ] Add Google Form URLs to get-involved.html (search for `data-form-url=""`)
- [ ] Set up corporate bank account
- [ ] Enable donations when prerequisites are met
- [ ] Produce first annual report and add to documents/
- [ ] Produce first audited accounts and add to documents/
- [ ] Update about.html transparency block when financial reports are ready
