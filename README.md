# Shops & Stories

A browser-only pretend shopping app with four shops:

- **The Daily Cup**: modern mocha café, 40 menu items, 7 AM–10 PM.
- **Between the Pages**: light academia bookstore, 12 departments, 10 AM–7 PM.
- **Cloud Nine**: Pastel Playful plushie store, 8 AM–6 PM. Bears, pets, wildlife and sea animals, fantasy creatures, clouds, stars and moons. No plush keychains. Sizes: Mini $5, Small $10, Medium $15, Large $25, Extra-large $35. White bags, blue starry boxes and pink tissue.
- **Woven**: elegant and trendy Ivory & Gold fashion boutique, 8 AM–7 PM. Tops $12, sweaters $20, dresses $30, skirts $18, jeans $25, trousers $25, jackets $35, shoes $30 and bags $20. No accessories department. Kraft & Ivory packaging with the chosen W logo.

## Run locally

Keep the files and assets folder together and open index.html, or run:

```sh
python3 -m http.server 8000
```

Visit http://localhost:8000. No installation or build step is needed.

## Behavior

Each shop has its own basket. The café suggests two complementary menu items after a customer adds any food or drink. Customers can add a pairing directly (with regular/decaf selection where available) or dismiss the suggestion. Browse by department, search, choose variants and check out with pretend Card, Cash or Mobile payment. All completed orders appear under Receipts. The bookstore awards one stamp per purchase and a free classic bookmark after every third bookstore purchase. Other shops do not award bookstore stamps.

Book prices: paperback $7, hardcover $10, special edition $15; popular books add $2. All purchases are pretend, with no tax, real payment or delivery. No payment details are requested.

Progress is saved in localStorage in the current browser and does not sync across devices. Clearing browser data removes it. Existing café/bookstore progress is preserved when upgrading. Google Fonts load if available, with local font fallbacks.

Product names and the clothing size/color options are an original starter catalogue. Shoe sizes are labeled US. Prices do not vary by clothing size or color. Special book editions are pretend shop editions.

## Files

- index.html: page structure and script loading.
- style.css: shared design and individual shop themes.
- app.js: original café/bookstore catalogues and core browser storage.
- shops.js: four-shop navigation, added catalogues, variants and checkout integration.
- assets/: approved Cloud Nine logo and Woven logo comparison artwork. CSS shows only the selected middle Woven logo.

The artwork is included for this app, not as a third-party brand asset library.
