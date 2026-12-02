# AMC-CARE- 
# AMC Care — Customer Care Portal
https://amcassist-stwjk6w5.manus.space check this out

AMC Care is a responsive, browser-based prototype for exploring home maintenance plans and demonstrating a customer care journey. It includes a public marketing site, plan discovery, sample account screens, service-request flows, and help and policy information pages.

> **Prototype notice:** This project is a front-end demonstration, not a live service. Plans, prices, customers, contracts, reviews and contact details are illustrative. Sign-in, registration, contact and service-request flows are simulated in the browser; they do not create live accounts, send messages, dispatch technicians, or persist records to a backend. The Privacy Policy page is prototype disclosure copy, not an approved production privacy policy. Do not enter real personal, financial, health or account information.

## Features

- Responsive AMC Care home page, with plan discovery and service-category highlights.
- Plan catalogue, plan details and plan comparison.
- Simulated sign-in, registration and password-reset screens.
- Customer dashboard, contracts, contract details and sample service-request history.
- Service-request form and confirmation flow, with illustrative statuses.
- Contact, About, Privacy Policy and Help Centre pages.
- Hash-based navigation, mobile layouts, visible keyboard-focus styles and reduced-motion support.

## Pages and routes

The app uses hash routes so the same `index.html` entry point serves each screen.

| Area | Route(s) |
| --- | --- |
| Home | `/#home` |
| Plans | `/#plans`, `/#plan/:id` |
| Account | `/#login`, `/#register`, `/#forgot` |
| Customer portal | `/#dashboard`, `/#contracts`, `/#contract/:id` |
| Service requests | `/#request`, `/#confirmation`, `/#requests` |
| Support and information | `/#contact`, `/#about`, `/#privacy`, `/#help` |

`manus-routes.json` is the route manifest. It also lists the three sample plan-detail routes explicitly.

## Project files

- `index.html` — document shell and app mount point; loads the stylesheet and JavaScript.
- `app.js` — hash router, page templates, illustrative data, and client-side prototype interactions.
- `app.css` — global, responsive and page-specific styles.
- `manus-routes.json` — public route declarations.
- `amc-care-logo.svg` — brand artwork asset.
- `TODO.md` — project outcomes and progress notes.

The site is implemented with plain HTML, CSS and JavaScript. There is no npm install or compilation step.

## Preview

For a quick local static preview, run a server from the project root:

```bash
python3 -m http.server 3000
```

Then open `http://localhost:3000`. For the full experience, use the project's Manus Preview: the homepage hero artwork is served from Manus Storage, which a basic local static server does not proxy.

## Checks

```bash
node --check app.js
git diff --check
```

## Before production use

Connect real authentication, persistence, messaging and service operations only after implementing and reviewing the required backend and security controls. Replace illustrative plans and contact details, confirm all service claims, and obtain legal and privacy review for the actual data practices before presenting the site as a live AMC Care service.
