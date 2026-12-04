# MarketHub — Group 9 Final Project

MarketHub is Group 9's final implementation of the **Chapter 9 Online Marketplace** case for the ISM 3113 Systems Analysis and Design final project. This responsive multi-vendor marketplace prototype connects consumers with independent businesses and demonstrates selected marketplace workflows using fictional data.

- **Live website:** [https://ethanv26.github.io/MarketHub-FinalProject/](https://ethanv26.github.io/MarketHub-FinalProject/)
- **GitHub repository:** [https://github.com/ethanv26/MarketHub-FinalProject](https://github.com/ethanv26/MarketHub-FinalProject)

The system was developed using the assigned UML diagrams, Group 8's stakeholder interview requirements, and their [Goodfolk Market prototype](https://pflores0926.github.io/goodfolk-market-prototype/). MarketHub adapts those analysis and design inputs into an interactive browser-based implementation.

## How to Use MarketHub

Use the **Demo as** selector in the top navigation to move between fictional roles:

- **Customer:** Browse and search products, view seller details and ratings, add items to the bag, place a simulated order, review order history, submit damaged-product claims, and approve or deny a seeded customer-service information-access request.
- **Seller:** The approved demo seller can manage listings and inventory, view and update orders belonging to its own shop, review seller status, and edit its return terms. An applicant can submit a simulated seller application; pending applicants cannot list products until an administrator approves them.
- **Administrator:** Review pending seller applications, approve or reject them, monitor marketplace orders with masked payment details, and review claims.
- **Customer service:** Review claims and update their workflow status. Claim approval is blocked until the case has reached the inspection-in-progress step. The support view also shows the seeded customer-information permission status.
- **Security technician:** Review simulated seller verification details, record a demo finding by flagging a seller for administrator review, and clear the flag.

The app's current workflows and interface are interactive, but they operate entirely in the browser. Seed data includes 12 products across four fictional businesses, sample orders and claims, and one pending support-access request.

## Working Features and Simulations

**Implemented in the browser:** Product search and category filtering; product details; cart quantity and removal controls; simulated checkout that adds orders; consumer order history; claim submission and status tracking; seller applications; admin approval and rejection; approved-seller product creation and inventory controls; store-scoped seller order views; seller return-policy editing; customer approval or denial of the seeded support-access request; security-team seller flags; localStorage persistence.

**Simulated or not implemented as external services:** Demo-role switching is not real authentication. Checkout does not process payments or collect card details. Seller identity, address, background, and security checks are illustrative only. Claim inspection and support communications are not connected to staff or external services. Notifications are in-page demo messages. There is no backend, real account registration/login, uploaded evidence storage, shipping carrier integration, or server-enforced access control.

## Technology

React, TypeScript, Vite, Tailwind CSS, and browser localStorage. No backend, paid API, or real payment service is required. Product photos and web fonts load from Unsplash and Google Fonts, so they require an internet connection.

## Run Locally

1. Install Node.js 20 or newer.
2. From this directory, run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` to type-check and create a production build in `dist`.
5. To preview the production build locally, run `npm run preview`.

## GitHub Pages Deployment

The production build uses relative asset URLs so it works from a GitHub Pages repository subpath. The build outputs one classic JavaScript bundle with the app CSS embedded, so the generated `dist/index.html` can also be opened directly from File Explorer in current browsers. Product photos and web fonts still require an internet connection.

The workflow at `.github/workflows/deploy-pages.yml` builds and deploys `dist` when changes are pushed to `main`. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Push the project source, `package-lock.json`, and workflow file; do not upload `node_modules`. The workflow publishes the generated `dist` artifact automatically.

For manual deployment using a Pages branch, run `npm run build` and publish the **contents of `dist`** (including `index.html` and the `assets` folder) to the root of the configured publishing branch. Do not publish the source folder instead of the built output.

## Demo Accounts

Select a demo role from the top-navigation **Demo as** menu; no passwords are used:

- Consumer — Jordan Lee
- Approved seller — Alex Morgan / Northstar Audio
- Pending seller — Avery Quinn / Juniper Paper Co.
- Administrator — Morgan Admin
- Customer service — Riley Support
- Security technician — Quinn Security

Changes persist in localStorage in the same browser profile. Use fictional demonstration data only.

## Architecture

- `src/App.tsx`: role-based prototype experience, sample data, localStorage persistence, and marketplace interactions.
- `src/styles.css`: responsive layout and component styling (Tailwind is configured and available for extension).
- `src/main.tsx`: React application entry point.
- `vite.config.ts`: relative production asset paths and static build configuration.
- `.github/workflows/deploy-pages.yml`: GitHub Actions workflow for GitHub Pages deployment.

## Known Limitations and Unconfirmed Requirements

- Role switching and access restrictions are client-side demonstrations, not production authentication or server-enforced authorization.
- Checkout is simulated. No real payment credentials are collected or processed.
- Verification, identity checks, security review, claim inspection, and notifications are simulated.
- Seller tier thresholds and the 5% demo fee are illustrative examples, not confirmed business rules. The 5% example is not a payment or fee calculation service.
- Stakeholders have not confirmed exact seller-tier thresholds, whether trusted sellers may create additional shops, external verification providers, expected traffic capacity, or final damaged-item claim procedures.
- The prototype has no real file upload, outbound messaging, shipping carrier, or persistent server database.

## Generative AI Use

Generative AI tools in Visual Studio Code were used as development assistance during implementation. Group members reviewed and refined the resulting project work. This statement describes the tool use generally and does not attribute specific prompts, decisions, or test results.

MarketHub uses fictional data and is an academic prototype. It does not claim production security, payment-security compliance, or regulatory compliance.
