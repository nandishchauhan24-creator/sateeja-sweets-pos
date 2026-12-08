SATEEJA SWEETS POS — STARTER BUILD

Files:
- index.html: complete browser-based POS app.

Run locally:
1. Extract the ZIP.
2. Open index.html in Chrome/Edge.
3. Use Products to add/edit/delete products. Each product needs a unique code and a rate per KG.
4. On the Billing page, click ADD to enter weight in grams, or click ₹ to enter the customer's amount. The app calculates the other value.
5. Generate Bill & Print to save the sale and open the browser print dialog.
6. Sales page shows daily/monthly totals, bill history, reprint, and CSV export.

Important notes:
- This starter build stores data in the current browser's local storage. It works immediately on one device.
- The Firebase settings panel currently saves configuration fields only; it does NOT yet synchronize data between devices. A Firebase project and secure authentication/Firestore integration are required before multi-device deployment.
- Print layout is browser-based and should be tested with the exact 58mm/80mm printer and driver. Choose the printer's paper size in the print dialog.
- GST is disabled by default. Set it in Settings only after confirming the correct tax treatment for the shop.
- Sample products/prices are illustrative placeholders; replace them with the shop's actual menu and prices.
