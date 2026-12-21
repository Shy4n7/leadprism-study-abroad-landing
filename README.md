# LeadPrism study abroad landing page

**A one-page site for a study abroad consultancy, with an enquiry form that sends leads to a Google Apps Script.**

[Live demo](https://leadprism-study-abroad-landing.vercel.app)

![Landing page with the consultation form](docs/screenshot.png)

## Features

- Hero section with a consultation form above the fold
- Form checks for name, phone number and destination before anything is sent
- Loading, success and error states
- Destinations and testimonials sections, responsive on phones

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Google Apps Script

## How to run

Needs Node.js 20.9 or newer.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:8080.

Set `NEXT_PUBLIC_GOOGLE_SCRIPT_URL` in `.env.local` to the URL of your own Apps Script web app. The script must accept a POST whose body is JSON with `name`, `phone`, `email`, `city`, `destination`, `qualification`, `ielts` and `intake`. Without the URL, the form shows an error.

Check the code with `npm run lint` and `npm run build`.

## Limitations

The form posts with `no-cors`, so the browser cannot read the reply. It shows "Application Received" whenever the request leaves the browser, even if the script then fails. A Next.js route that forwards the request would fix this.

## What I learned

- How to collect leads without running a backend, and what the `no-cors` shortcut costs in error handling.
- How to keep a form's values, errors and submit state together in one React component.
