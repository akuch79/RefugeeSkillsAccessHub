# RefugeeSkills-AccessHub

A multilingual, single-page web platform connecting refugees and displaced professionals with legal work pathways, responsible employers, and financial opportunities.

The project provides public pages for job seekers and employers, country and currency information, account flows, job posting and application workflows, and a dashboard for recruiters.

## Website file

The app is contained in:

- [`RefugeeSkills-AccessHub (6).html`](RefugeeSkills-AccessHub%20(6).html)

It includes the HTML, CSS, and JavaScript needed for the interface.

## Features

- Job seeker dashboard and application tracking
- Employer and recruiter dashboards
- Job posting and application forms
- Role-based login and account navigation
- Country explorer with verified/unverified status indicators
- Currency and time-zone formatting
- Multilingual interface support
- Light and dark theme support
- Responsive mobile and desktop layouts
- Browser-only demo mode when no backend is available
- Supabase and optional server/API integration hooks
- Encrypted application handling in compatible integrated environments
- Accessible skip-link navigation and keyboard focus styles

## Run locally

No build step is required.

### Option 1: Open the HTML file

Open `RefugeeSkills-AccessHub (6).html` directly in a modern browser.

> Browser account storage and server features are more reliable when the app is served over HTTP or HTTPS.

### Option 2: Use a local server

From the repository directory, run:

```bash
python3 -m http.server 3000
```

Then open:

```text
http://localhost:3000/RefugeeSkills-AccessHub%20(6).html
```

You can also use VS Code Live Server or any static web server.

## Browser-only demo mode

The app can run without a shared backend:

- Accounts are stored in browser `localStorage`
- Passwords are hashed locally with PBKDF2/SHA-256
- Jobs and applications are stored only in the current browser
- Demo data is clearly identified in the interface

Demo mode is intended for previews and local testing, not as production storage.

## Backend configuration

The file contains placeholders and integration logic for several backend options.

### API server

Set the API base URL before the main application script:

```html
<script>
  window.RSG_API_BASE = "https://your-api.example.com";
</script>
```

Expected authentication endpoints include:

```text
POST /api/auth/register
POST /api/auth/login
```

When no API base is configured, the app can fall back to browser-only authentication and storage.

### Supabase

Supabase settings are configured near the top of the HTML file:

```javascript
window.RSG_SUPABASE = {
  url: "",
  anonKey: ""
};
```

Add the project URL and public anonymous key to enable an integrated Supabase setup. Leaving the values empty allows the app to continue using the Node server or browser-only mode.

Some builds may support configuration by opening the app with `?setup` at the end of the address.

## Privacy and security

- Do not enter passport numbers, refugee IDs, or other unnecessary sensitive information in demo forms.
- Applications provide consent controls before sharing details.
- The interface does not provide legal advice or decide work eligibility.
- Production deployments should use HTTPS and a secure, access-controlled backend.
- Store only the minimum data required, and add privacy, retention, audit, consent, and data deletion policies.
- Supabase anonymous keys are public and must be paired with secure Row Level Security policies.
- Demo-mode browser storage should not be used for confidential records.

## Translation support

The interface includes English, French, Arabic, Spanish, Portuguese, and additional translation entries. Some interface text may remain in English until it is fully translated.

Arabic, Persian, and Urdu are handled with right-to-left document direction.

## Deployment

### GitHub Pages

1. Open repository **Settings**.
2. Select **Pages**.
3. Choose the `main` branch and `/ (root)` folder.
4. Save.

The HTML file can then be opened at the GitHub Pages URL, for example:

```text
https://akuch79.github.io/RefugeeSkillsAccessHub/RefugeeSkills-AccessHub%20(6).html
```

### Static hosting

The app can be deployed to Netlify, Cloudflare Pages, Vercel static hosting, or another static host without a build command.

Set the published directory to the repository root and upload `RefugeeSkills-AccessHub (6).html`.

## Project status

This repository is currently a public-facing prototype. Listings, country records, partners, and provider information are demo or unverified unless backed by a reviewed data source.

Before production use:

- connect and secure a backend
- configure environment-specific API values
- verify countries, providers, partners, and legal sources
- add formal authentication and authorization
- run accessibility and security audits
- add automated tests
- define a privacy policy and terms of use

## Important disclaimer

RefugeeSkills Global is educational and informational. It does not provide legal advice, decide immigration status or work authorization, guarantee employment or financial access, or replace qualified legal or financial professionals.

## License

No license is currently specified. Add a `LICENSE` file before permitting reuse, modification, or distribution by others.
