# SheGlow | Task 4: E-Commerce Engine with Checkout Sandbox

**Author:** Anele Olwethu Jingela  
**Programme:** Progree Software Development Internship

## Overview
SheGlow is an educational full-stack beauty e-commerce application with customer accounts, persistent shopping state and Stripe-hosted test checkout in South African rand. It demonstrates backend payment verification and inventory adjustment without charging real money.

## Features
- Product catalogue, product details, wishlist and persistent shopping bag.
- Customer registration and login using bcryptjs password hashing and JWT authentication.
- Stripe Checkout sandbox and customer order history.
- Backend verification of Stripe session details before fulfilment.
- Transactional inventory adjustment and removal of purchased cart quantities after verification; stock conflicts are flagged for review.
- Admin Studio for stock and price updates and order fulfilment.
- Optional Gmail order confirmation via Nodemailer.

## Technology stack
HTML5, CSS3, vanilla JavaScript, Node.js (20+ recommended), Express, MySQL, mysql2, bcryptjs, jsonwebtoken, dotenv, Helmet, express-rate-limit, Nodemailer and Stripe Checkout REST API (native fetch, not Stripe SDK).

## Structure
```text
server.js
stripe-checkout.js
package.json
.env.example
database/
  setup.sql
  add-products.sql
  add-bath-products.sql
  product-images.sql
  demo-payments.sql
public/
  index.html
  app.js
  style.css
  images/
```

## Database
The `sheglow` database contains users, products, cart_items, wishlist, orders and order_items. Prices are stored in cents. The checkout module creates pending orders and verifies payment before adjusting inventory. Cancelled or unpaid sessions preserve the shopping bag.

## API overview
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/register, /api/login | Account access |
| GET | /api/products | Catalogue |
| GET / PUT | /api/cart, /api/cart/:id | Shopping bag |
| GET / POST | /api/wishlist, /api/wishlist/:id | Wishlist |
| GET / POST | /api/checkout | Checkout readiness / session creation |
| POST | /api/verify | Payment verification |
| GET | /api/orders | Order history |
| GET / PUT | /api/admin, /api/admin/products/:id, /api/admin/orders/:id | Admin operations |

## Testing checklist
Register and sign in; check cart persistence; complete Stripe test checkout; verify paid order, stock change and purchased cart quantities; test cancellation and repeated verification; check admin access. These are manual test instructions, not a claim that tests have passed.

## Setup and operational notes

Local educational beauty store. All products, packaging illustrations, prices and stock are fictional. Prices stored in cents. No real payments.

## Windows setup
1. Extract ZIP, open the inner SheGlow folder in VS Code (the folder containing package.json).
2. In MySQL Workbench connect as root, open database/setup.sql and execute all. This creates a separate sheglow database. Set a strong password for the new account: ALTER USER 'sheglow_app'@'localhost' IDENTIFIED BY 'YOUR_NEW_PASSWORD';
3. PowerShell: Copy-Item .env.example .env (only if .env does not exist). Edit DB_PASSWORD to match. Generate JWT secret: node -p "require('crypto').randomBytes(48).toString('hex')" and paste into JWT_SECRET. Save.
4. npm install then npm start. Open http://localhost:4000. Node 20+ recommended.
5. Register, sign in, add products, sign out and sign in to verify persistent cart. Register a second account to check isolation.
6. For admin, register your own account, then as root execute USE sheglow; UPDATE users SET role='admin' WHERE email='YOUR_REGISTERED_EMAIL'; Sign in again and open Studio.
7. Configure Stripe sandbox checkout using the instructions below.
8. Optional Gmail order confirmation: set EMAIL_USER and EMAIL_PASS (Google app password), restart. Recipient is registered customer. Only use accounts you control during testing.

## Product image updates
For an existing catalog, select the existing SheGlow database and execute `database/product-images.sql`. It updates the original catalog image paths and can be run again safely. Fresh installations get the new paths from `database/setup.sql`.

## Add the expanded catalog
For an existing installation, select the existing SheGlow database and execute `database/add-products.sql`. It adds the twelve new products and leaves existing product rows intact. You can run it again safely. Fresh installations get the expanded catalog from `database/setup.sql`.

Run `database/add-bath-products.sql` to add the four bath and hand care products to an existing installation. This update can also be run again safely.

## Stripe Checkout Sandbox

- Set `PAYMENT_MODE=stripe`, `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY` in the local `.env` using test keys from the same Stripe sandbox. Set `APP_URL` to the address you use in the browser and restart.
- Proceed from Bag to Checkout and enter a delivery address. Stripe hosts the card form and accepts [test cards](https://docs.stripe.com/testing) in ZAR.
- SheGlow verifies payment on return. If you close the browser before returning, sign in and use **Check payment** in Orders. Cancelled and unpaid sessions leave the bag and stock saved. A confirmed payment with a stock conflict is flagged Review.
- Existing orders are preserved and no database migration is required. Webhook fulfillment and automatic refunds are not configured.

## Limitations
Local demonstration, not production-ready. Product imagery is generated from SheGlow packaging references. No uploads, product creation UI, password recovery, email verification, webhook or refund automation. Admin can change stock/price and fulfil paid orders. JWT is stored in sessionStorage for this demo; expires after two hours. Before public deployment use HTTPS, stronger session controls, verified emails, payment webhooks, inventory reservations, privacy controls and integration tests. Never commit .env. If port 4000 is occupied change PORT and APP_URL together. If access denied check account and password in .env and Workbench. Do not delete TaskFlow.

## Verification status
Documentation reviewed against the supplied source archive. Live browser, database and external payment tests were not performed during this review.
