# StoreFlow Frontend

![Sign in · Account session  /  New order · Submit line items  /  Purchase history · Edit or remove](.github/images/guide.svg)

StoreFlow is a React 18 client for recording customer orders and reviewing purchases. This fork uses JavaScript, React Router 6, Axios and React Scripts. A separate service handles authentication and order storage.

## Run the client

Install Node.js and npm, then run these commands in the folder containing [package.json](package.json).

```bash
npm ci
npm start
```

Open the development URL printed in the terminal. For a production bundle, run `npm run build` and inspect `build/`. A successful build checks the frontend only.

## Before entering any data

The [auth context](src/context/AuthContext.js), [dashboard](src/components/Dashboard.js), [order form](src/components/OrderForm.js), [purchase history](src/components/PurchasedProducts.js) and [settings](src/Settings.js) each define `API_BASE_URL` as `https://store-flow-api.vercel.app`. A locally running browser can still send requests to that hosted service.

For a local integration test, point **all five constants** at your own compatible test backend. The separate [config module](src/config.js) reads environment variables, but these components use their own constants. Use fictional customer data and a disposable account.

## Follow an order

| Route | Behavior | Implementation |
| --- | --- | --- |
| `/login` and `/register` | Establish the account session. | [Login](src/components/Login.js) · [Registration](src/components/Register.js) |
| `/dashboard` | Fetch the signed-in shop's orders. | [Dashboard](src/components/Dashboard.js) |
| `/new-order` | Add customer details and product lines with names, quantities and prices. | [Order form](src/components/OrderForm.js) |
| `/purchased-products` | Review, edit or delete an existing order. | [Purchase history](src/components/PurchasedProducts.js) |
| `/settings` | Adjust dashboard preferences or update the profile. | [Settings](src/Settings.js) |

The [router](src/App.js) wraps protected pages in [PrivateRoute](src/components/PrivateRoute.js). The auth context checks the session against `/api/auth/me`. The order screens read and create records at `/api/orders` and use the order ID for updates and deletions.

## Check a test deployment

1. Sign out and try opening `/dashboard`. Check the redirect to login.
2. In a test account, create a two-line order and find it in purchase history. Reload and confirm that both quantities persisted.
3. Change a dashboard preference and reload. The browser stores display preferences under `dashboardSettings`, separately from orders on the server.

If the page renders but orders fail to load, check the request destination and response status in the browser's Network panel before changing the UI.

---

Forked from [SENODROOM/StoreFlow-Frontend](https://github.com/SENODROOM/StoreFlow-Frontend).
