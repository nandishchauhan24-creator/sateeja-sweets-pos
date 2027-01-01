SATEEJA SWEETS POS — FINAL FEATURE BUILD

Included
- Existing sweets billing, product management, barcode label printing, GST settings and thermal receipt printing.
- Firebase Authentication and live sync for catalogue, settings, restaurant tables and orders.
- Optional per-product stock tracking: enable/disable tracking, opening stock, received stock, manual reduction/set, low-stock warning, and sale deduction.
- Separate Restaurant POS: add tables, save multiple order rounds per table, combine all rounds into one final bill, and print only the final bill. No KOT printing.
- Admin-only bill history, bill search/date filter, reprint and delete.
- Append-only audit collection for stock adjustments and bill deletions.

IMPORTANT FIREBASE SETUP
1. Firebase Authentication > Sign-in method: enable Email/Password.
2. Create a separate Firebase Authentication account for each staff member. Do not share the administrator password.
3. Firestore > Rules: publish the supplied Sateeja-Sweets-Firebase-Rules.txt.
4. Create the FIRST admin role document manually in Firestore (Console bypasses rules):
   Collection path: shops / sateeja-sweets-pos / users / {ADMIN_AUTH_UID}
   Fields: role = "admin" (string)
   Get ADMIN_AUTH_UID from Firebase Authentication > Users.
5. For each cashier, create:
   shops / sateeja-sweets-pos / users / {CASHIER_AUTH_UID}
   Fields: role = "cashier" (string)
6. Sign in to the POS with each person's own email/password. Admin history is visible only to role=admin accounts. Cashiers can create bills but cannot read/delete bill history.
7. Keep Firebase project authorized domain configured for the website's HTTPS hostname.

DATA MODEL
- Shared catalogue, settings, table state and restaurant orders: shops/sateeja-sweets-pos/config/main
- Bills: shops/sateeja-sweets-pos/sales/{billId}
- Roles: shops/sateeja-sweets-pos/users/{uid}
- Append-only audit: shops/sateeja-sweets-pos/audit/{auditId}

MIGRATION NOTES
- Existing product/catalogue data in config/main is retained.
- Existing sales remain in the sales collection. Admin access requires the new users/{uid} role document.
- Existing single shared login will not automatically become admin. Add its UID as role=admin in Firestore Console.
- If you use stock tracking, enable it per product and enter an accurate opening stock before selling.

LIMITATIONS / OPERATIONS
- This is a browser-based POS. The browser's print dialog/OS print service may still appear; a website cannot guarantee silent Bluetooth printing on every Android device.
- Stock is synchronized through the shared POS config document. For high-volume simultaneous billing across many devices, a server-side transactional stock API is recommended to prevent race-condition overselling.
- Restaurant orders are table-based and combine into one final bill. KOT is intentionally not included.


BARCODE + MENU UPDATE
- Product Management now has an optional Existing Barcode field. Enter a barcode manually or use Scan barcode on a supported phone browser.
- Billing supports USB/Bluetooth keyboard-wedge scanners: focus the search box, scan, and press Enter (most scanners send Enter automatically).
- Phone camera scanning uses the browser BarcodeDetector API and requires HTTPS, camera permission, and a compatible browser (Chrome on Android is recommended).
- Existing product barcode is used for barcode label printing; SKU is used when no separate barcode is saved.
- The 133-item Sateeja menu catalogue is merged into the product list after cloud data loads. Existing product records are retained; matching product names are not duplicated.
- Barcode values are stored in the existing products array. No Firestore rules/schema change is required for this update, provided current rules already permit the POS to update its products document.
