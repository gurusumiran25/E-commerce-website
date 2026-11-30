# E-commerce Store — React Frontend

A React storefront for browsing products and categories, searching the catalog, viewing product details, managing a cart, and accessing order and account screens.

## Tech stack

React 18, Redux Toolkit, React Router, Bootstrap

## Run locally

Prerequisite: Node.js.

```bash
git clone https://github.com/gurusumiran25/E-commerce-website.git
cd E-commerce-website/frontend
npm install
npm start
```

The development server opens at http://localhost:3000.

## Backend connection

The frontend reads its local service URLs from `frontend/src/config.js`. The checked-in configuration points to the API gateway at `http://localhost:8090`.

The companion Spring Boot services are in [E-commerce-website-backend](https://github.com/gurusumiran25/E-commerce-website-backend). Start and configure the backend before using product, cart, account, and order flows.

## Repository layout

`frontend/` contains the React application. This repository does not include the backend services.
