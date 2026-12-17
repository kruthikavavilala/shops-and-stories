# Shops and Stories

A pretend shopping app featuring **The Daily Cup** café and **Between the Pages** bookstore.

## Run locally

Keep `index.html`, `style.css`, and `app.js` together. Open `index.html` in a browser, or serve the folder with:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Included

- Time-based welcome greeting and a choice of shops.
- Café menu with 40 items, dine-in or takeaway, and decaf coffee options.
- Twelve bookstore departments with real and invented titles, format prices, and a popular-title surcharge.
- Separate baskets, pretend checkout, receipts, and a bookmark after every three bookstore purchases.
- The ability to add book titles to the local catalogue.

## Notes

This is a browser-only simulation. It does not take real payments or arrange deliveries. No payment credentials are requested. Orders, baskets, added books and bookmark progress are saved in localStorage in the current browser; they do not sync between devices. Clearing browser data removes that progress. Google Fonts are loaded when available, with local font fallbacks.

Book prices are $7 paperback, $10 hardcover, $15 special edition, plus $2 for titles marked popular. No pretend sales tax is added.

Cloud Nine and Woven are planned but are **not included** in this version.

## Files

- `index.html`: page structure.
- `style.css`: responsive visual design.
- `app.js`: catalogues and app behavior.
