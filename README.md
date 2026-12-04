# MarketHub

MarketHub is a responsive multi-vendor marketplace prototype for the ISM 3113 Systems Analysis and Design project. It uses React, TypeScript, Vite, Tailwind CSS, and browser localStorage. No backend, paid API, or real payment service is required.

## Run locally

1. Install Node.js 20 or newer.
2. From this directory, run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` to type-check and create a production build in `dist`.
5. To preview the production build locally, run `npm run preview`.

## GitHub Pages

The production build uses relative asset URLs so it works from a GitHub Pages repository subpath. The build outputs one classic JavaScript bundle with the app CSS embedded, so the generated `dist/index.html` can also be opened directly from File Explorer in current browsers. Product photos and web fonts still load from Unsplash and Google Fonts, so those require an internet connection.

The workflow at `.github/workflows/deploy-pages.yml` builds and deploys `dist` when changes are pushed to `main`. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Push the project source, `package-lock.json`, and workflow file; do not upload `node_modules`. The workflow publishes the generated `dist` artifact automatically.

For manual deployment using a Pages branch, run `npm run build` and publish the **contents of `dist`** (including `index.html` and the `assets` folder) to the root of the configured publishing branch. Do not publish the source folder instead of the built output.

## Demo accounts

Use the **Demo as** selector in the top navigation to switch roles without passwords:

- Consumer — Jordan Lee
- Approved seller — Alex Morgan / Northstar Audio
- Pending seller — Avery Quinn / Juniper Paper Co.
- Administrator — Morgan Admin
- Customer service — Riley Support
- Security technician — Quinn Security

The demo data includes 12 products from four fictional businesses, orders, damaged-product claims, and a pending support-access request.

## Included workflows

- Search and browse products, view details, add to cart, and complete simulated checkout.
- View consumer order history and submit damaged-product claims.
- Approve or deny customer-service access to private customer information.
- Submit seller applications and approve or reject applicants through the admin portal.
- Manage approved-seller listings, inventory, and store-only orders.
- Configure seller return terms while the mandatory damaged-item return option remains in place.
- Review claim status updates in the customer-service portal.
- Review simulated seller checks and flag accounts in Trust & Safety.
- Persist demo changes in localStorage. Use the same browser profile to keep changes between sessions.

## Architecture

- `src/App.tsx`: role-based prototype experience, sample data, localStorage persistence, and marketplace interactions.
- `src/styles.css`: responsive layout and component styling (Tailwind is configured and available for extension).
- `src/main.tsx`: React application entry point.

## Known limitations and unconfirmed stakeholder requirements

- Roles and access checks are a client-side demonstration, not production authentication or server-enforced authorization.
- Images are loaded from static Unsplash image URLs; internet access is needed to display them. They are not API integrations.
- Checkout is simulated. No real payment credentials are collected or processed.
- Verification, identity checks, security review, claim inspection, and notifications are simulated.
- Seller tier thresholds and the 5% demo fee are configurable examples, not confirmed business rules.
- Stakeholders have not confirmed exact seller-tier thresholds, whether trusted sellers may create additional shops, external verification providers, expected traffic capacity, or final damaged-item claim procedures.
- The prototype has no real file upload, outbound messaging, shipping carrier, or persistent server database.

Fictional data only. This prototype does not claim production security, payment-security compliance, or regulatory compliance.
