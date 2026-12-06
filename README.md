# PageMyServices

Landing page to offer my freelance web development services: intro, services, why me, projects, results, testimonials, FAQ and a "book a call" form that sends the lead by email through a small PHP back end.

**Category:** Personal · Freelance services landing page
**Status:** Completed
**Stack:** Angular 16 · TypeScript · SCSS · Bootstrap 5 · AOS

The back end lives in [BackPageMyServices](https://github.com/raymondragonn/BackPageMyServices).

## Features

- Single-page landing built from section components: header, intro, about, services, why me, projects, results, testimonials, FAQ, book a call and footer.
- Scroll animations with AOS.
- "Book a call" reactive form (name, email, how they found me, budget, website goal, current website, comments) posted as JSON to the PHP API.
- Notification service for submit feedback.

## Getting started

Requirements: Node.js and the Angular CLI 16. Run the back end (BackPageMyServices) on a PHP server for the form to work.

```bash
npm install
npm start          # ng serve, http://localhost:4200
npm run build      # production build into dist/
```

The API URL is set in `src/env/env.ts` (`apiLocal`); switch it to your local PHP endpoint (for example `http://localhost/BackPageMyServices/index.php`) during development.
