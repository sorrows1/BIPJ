# Pulse Rewards

Pulse Rewards is a mobile-friendly loyalty rewards prototype. Customers sign in with Google, browse merchant offers, and exchange points for vouchers. At checkout, they can show a QR code for the cashier to scan.

## What it does

- **Browse offers.** Search by merchant or offer name, or browse eight categories, including food, groceries, travel, and shopping.
- **Claim and use vouchers.** Claiming an offer assigns an available voucher code to the customer and deducts its points cost. The customer can open the voucher from **My Rewards** and present its QR code. Opening the scan link marks the voucher as used.
- **Manage the catalog.** Dashboard screens cover offer listings, creation, editing, and deletion. An offer includes a merchant, points price, expiry date, and voucher codes.

## How it is built

- [Client](client/src/App.js) uses React, Material UI, Redux Toolkit, and React Router for the storefront, voucher wallet, and dashboard.
- [Server](server/app.js) uses Express, Passport for Google sign-in, and Sequelize with MySQL for user balances, offers, and voucher codes.
