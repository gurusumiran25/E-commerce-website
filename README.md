# E-commerce Store — React Frontend

A React 18 storefront frontend for browsing a product catalogue, navigating categories and sections, searching for products, viewing product details, managing a cart, and accessing account and order experiences.

This repository contains the **frontend only**. The companion Spring Boot backend is maintained separately.

## Project links

- **Frontend source:** [E-commerce-website](https://github.com/gurusumiran25/E-commerce-website)
- **Backend services and API gateway:** [E-commerce-website-backend](https://github.com/gurusumiran25/E-commerce-website-backend)

## Features represented in the frontend

- Home, category, section, product-detail, and product-search routes
- Product and category presentation components
- Cart and order pages
- Login and registration forms, with user-session validation
- Redux Toolkit state management
- API query modules for catalog, cart, orders, reviews, and users

These are implemented frontend flows and integrations. Successful end-to-end operation depends on the companion backend and its database being configured and running.

## Technology stack

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| React Router 6 | Client-side navigation |
| Redux Toolkit / React Redux | Application and authentication state |
| Bootstrap 5 | UI styling |
| JavaScript | Frontend application logic |
| Node.js and npm | Development and build tooling |

## Architecture

The frontend sends service requests through a local API gateway. The checked-in configuration in `frontend/src/config.js` points the three backend URL constants to `http://localhost:8090`.

The companion backend repository documents three Spring Boot services and a Spring Cloud Gateway:

| Backend component | Responsibility |
|---|---|
| Backend One | Products, categories, sections, and reviews |
| Backend Two | Cart and orders |
| Backend Three | User operations |
| API Gateway | Routes frontend requests; listens on port 8090 |

See the [backend README](https://github.com/gurusumiran25/E-commerce-website-backend#readme) for database configuration and service startup guidance.

## Run the frontend locally

### Prerequisites

- Node.js and npm
- The companion backend stack and MySQL database, if you want to exercise API-backed features

### Start the React application

```bash
git clone https://github.com/gurusumiran25/E-commerce-website.git
cd E-commerce-website/frontend
npm install
npm start
```

The Create React App development server is available at:

```text
http://localhost:3000
```

### Backend configuration

The default API gateway URL is configured in `frontend/src/config.js`:

```js
http://localhost:8090
```

Start and configure the backend services before testing catalogue, cart, account, review, and order operations. Follow the backend repository's README for MySQL credentials, service ports, and gateway startup.

## Available npm scripts

Run these commands from the `frontend/` directory:

| Command | Purpose |
|---|---|
| `npm start` | Start the development server |
| `npm test` | Run the Create React App test runner |
| `npm run build` | Create an optimized production build |

## Repository structure

```text
E-commerce-website/
└── frontend/
    ├── public/
    ├── src/
    │   ├── components/   # Cards, forms, header, modals, reviews
    │   ├── fetch/        # Backend request/query modules
    │   ├── hooks/
    │   ├── pages/        # Home, category, product, search, cart, orders
    │   ├── store/        # Redux state
    │   ├── assets/
    │   ├── App.js
    │   └── config.js
    ├── package.json
    └── package-lock.json
```

## Scope and current limitations

- This repository contains the React frontend; backend source is in the companion repository.
- The default API configuration targets localhost. A deployed frontend needs an environment-appropriate API URL and corresponding backend CORS/network configuration.
- No hosted live demo or verified end-to-end deployment is documented here.
- The repository does not currently provide a screenshot gallery, automated end-to-end test evidence, or a complete one-command setup for the full stack.
- Do not use real customer credentials or personal data in a public demo.

## Recommended next engineering improvements

1. Add a documented environment-based API URL instead of relying only on localhost constants.
2. Provide a safe sample configuration and a complete local setup guide for the frontend, gateway, services, and database.
3. Add component and integration tests for authentication, product search, cart updates, and order flows.
4. Add screenshots or a short demo recording after verifying the application against a running backend.
5. Document error handling, loading states, and authentication/token-storage behavior.

## Skills demonstrated

React frontend development, reusable component design, client-side routing, Redux state management, REST API integration, and multi-service application integration.
