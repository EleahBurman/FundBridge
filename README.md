# FundBridge: Funding Opportunities and Sponsorship Requests

**Authors:** Ankita Mandalam and Agilan Balaraman

**Class Link:** [CS 5610 Web Development](https://johnguerra.co/classes/webDevelopment_online_fall_2026/)

**Live site:** [Open FundBridge on Render](https://fundbridge-b9s0.onrender.com/)

**Design document:** [Design Document](design-docs/design-document.md)

## Project objective

FundBridge helps startups, student organizations, and nonprofits find funding or request sponsorship. The Opportunity Board collects grants, accelerators, fellowships, and pitch competitions in one searchable place. The Sponsorship Board lets organizations post events that need sponsors and lets companies find events to support.

## Screenshot

Home Page:

![FundBridge home page](design-docs/screenshots/Landing-page.png)

Opportunity Board:
![FundBridge Opportunity Board](design-docs/screenshots/opportunity-page.png)

Sponsorship Board:
![FundBridge Sponsorship Board](design-docs/screenshots/sponsorship-page.png)

## Final project updates

This iteration applies design, accessibility, and usability changes based on usability studies with three participants per team member.

### Design

- Typography: Source Serif 4 for headings and Source Sans 3 for body text, a matched pair from one superfamily.
- Color palette: navy text, a blue accent for primary actions, neutral outlined buttons for cancel and remove, and red outlined buttons for delete, used the same way on every page.
- Layout: the Sponsorship pages now share the Opportunity pages' widths, spacing, card style, and header layout, with the page title at top left and the main action at top right.

### Accessibility

- One `<main>` landmark per page, with headings in order, which cleared the axe violations on the Sponsorship pages.
- Every page passes axe DevTools with 0 issues, and the whole app can be used with the keyboard, with a visible focus ring.

### Usability fixes

Sponsorship Board:

- Budget and audience filters on the board.
- Sponsor benefits shown on each card.
- Saved requests keep their partnership decision.
- A "Saved ✓" state after saving, and a "Log in to save" link for logged-out users.
- Logging in or signing up returns you to the page you came from.
- Event dates shown correctly.

Opportunity Board:

- Filters are kept in the URL, so Back and shared links keep them.
- A "My posts" button.
- Eligibility shown on each card.
- Arts, Other, and Not applicable options.
- "Log in to save" returns you to the filtered board.

## How to use

1. Browse either board without an account, using search, filters, and sorting.
2. Create an account to post opportunities or sponsorship requests. You can edit or delete only your own posts.
3. Save items and track their status from your saved lists.

## Tech stack

React with Hooks (Vite, React Router, PropTypes), Node.js, Express, MongoDB (native driver), and Passport (local strategy) with sessions stored in MongoDB.

## Instructions to build

1. Install Node.js 20 or later.
2. Clone the repository.
3. Backend: `cd backend`, run `npm install`, copy `.env.example` to `.env`, and fill in `MONGO_URL`, `DB_NAME`, `SESSION_SECRET`, and `DEMO_PASSWORD`.
4. Seed the database from `backend`:
   - `npm run seed:opportunities` adds 800 synthetic funding opportunities owned by the `demo_daniel` account.
   - `npm run seed:sponsorships` adds 800 synthetic sponsorship requests.
5. Frontend: `cd frontend` and run `npm install`.
6. Start the backend with `npm run dev` in `backend`.
7. Start the frontend with `npm run dev` in `frontend`.
8. Open http://localhost:5173.

Production build: run `npm run build` in `frontend`, then `npm start` in `backend`, and open http://localhost:3000.

## License

[MIT](LICENSE)
