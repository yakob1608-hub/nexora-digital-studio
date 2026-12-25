# Jabel Burger House — Full Restaurant Website Demo

A full-width, responsive, multi-page restaurant website using the supplied Jabel cream-and-gold visual direction and real food photography.

## Pages
- `index.html`: full landing page with hero photography, featured products, restaurant story, reviews, and visit CTA.
- `menu.html`: 12 products across burgers, sides and drinks with category filters and add-to-bag actions.
- `about.html`: brand story, food philosophy and values.
- `reservation.html`: booking form with date validation and locally saved demo requests.
- `checkout.html`: delivery details, cash-on-delivery / pickup selection, fee calculation and demo order confirmation.

## Demo interactions
- Persistent basket shared between pages using browser localStorage.
- Quantity controls, subtotal, delivery fee waiver for orders of ETB 1,500 or more, and checkout summary.
- Demo orders and reservation requests are stored in the current browser only.
- Responsive navigation and menu category filtering.

## Important
This is a front-end demo. No real restaurant receives orders or reservations. No payment is collected. Order and reservation data stays in localStorage on the device/browser where it was entered. Restaurant identity, contact details, address, hours, menu and ETB prices are fictional demo content.

## Run locally
Open `index.html` or run `npx serve .` from the project directory.
