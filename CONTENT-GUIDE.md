# Content guide for trustees

This guide explains how to update the Heart Gate Foundation website. You do not need to know HTML. You only need to edit simple text files.

## How to add a completed activity to the impact ledger

1. Open the file `content/impact.json`
2. Add a new entry inside the square brackets. Copy this format exactly:

```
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

3. Replace each value with the real details of the activity.
4. The "programme" must be one of: Health Access, Livelihood Support, Food Relief, Education Grants
5. The "state" must match a Nigerian state name exactly (e.g. Lagos, Ogun, FCT)
6. Save the file. The website updates automatically.

## How to add a news post

1. Open the file `content/news.json`
2. Add a new entry. Copy this format:

```
{
  "date": "2026-10-15",
  "title": "Short descriptive title",
  "body": "What happened, where, and what it means.",
  "location": "Lagos",
  "programme": "Health Access"
}
```

3. The "programme" field is optional. Set it to null if the news is general.
4. Post something every month, even if short. A quiet news page raises questions.

## How to update programme information

1. Open the file `content/programmes.json`
2. Find the programme you want to update.
3. Edit the relevant field (summary, description, who, status, etc.)
4. This file is the single source of truth. The homepage, apply page and individual programme pages all read from it.

## How to add a document

1. Save the PDF file in the `documents/` folder.
2. Link to it from the relevant page (usually about.html, in the governance section).
3. For view-only documents, add them to the viewer in `view-document.html`.
4. For downloadable documents, link directly with a `download` attribute.

## How to connect a Google Form

1. Create the form in Google Forms.
2. Open `content/programmes.json`.
3. Find the programme and set its `form_url` value to the Google Form URL.
4. The "Register your interest" buttons on the website will automatically link to the form.

## How to enable donations

Before enabling donations, you need:
- A corporate bank account in the foundation's name
- A payment link from Paystack or Flutterwave
- At least one real entry in the impact ledger

Then edit `donate.html` and replace the placeholder content with the bank details and payment link.

## Important rules

- Every claim on the website must be specific and verifiable. No invented figures.
- Never publish photos of people in distress or children's faces without consent.
- Use plain English, short sentences, active voice.
- Every completed activity must appear in the impact ledger. No exceptions.
