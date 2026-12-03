# AMORE Perfumes

Perfume store (Arabic / English), Firebase backend (Firestore + Auth), hosted on GitHub Pages.

- `index.html` storefront, `admin.html` admin panel (sign in with the admin account).
- `firestore.rules` Firestore security rules (only the admin email can write products/orders).
- Product photos uploaded in the admin are resized in the browser and saved in the product document (the free Spark plan has no Cloud Storage).
