# Queen Store — Supabase-connected frontend

## Run locally
1. Open this folder in VS Code.
2. Use the Live Server extension and open `index.html`.
3. Keep an internet connection available for the Supabase JS CDN and Supabase project.

## Connected features
- Browser Supabase client in `assets/supabase-config.js`.
- Storefront catalogue reads published products from `public.products` and their related brand/category names.
- Product cards use the database price, condition, storage, stock and first image URL.
- Cart remains in browser `localStorage`; product identifiers are Supabase UUIDs.
- Account page supports Supabase email/password sign-in and sign-up.
- Admin page checks the signed-in user's `profiles.role` and only opens for `admin` accounts.
- Admin overview reads products, orders, customers and message count.
- Admin can add, edit basic fields (name, price, stock) and delete products through existing RLS policies.
- Checkout reads current product names, prices and stock from Supabase.

## Important limitations before production
- Checkout does **not** submit an order yet. The current RLS policies intentionally do not allow customer INSERT into `orders` or `order_items`. Deploy a secure Supabase Edge Function that validates current prices and stock, calculates totals server-side, and creates the order transactionally before enabling real checkout.
- The cart is local to the browser and is not synchronized between devices.
- Admin product image input currently accepts a public image URL. Configure a Storage bucket and upload flow before using private storage.
- Configure Supabase Auth email confirmation, password reset, allowed redirect URLs, and production domain settings.
- Confirm your actual business delivery fees, phone number, policies, and product inventory before publishing.
- Never place a `service_role` key or other secret in browser code. The publishable key is expected to be public; RLS must remain enabled.

## Existing database schema
This frontend is adapted to the existing tables and columns inspected for this project: `profiles`, `brands`, `categories`, `products`, `orders`, `order_items`, `messages`, and `wishlists`. It uses the existing enum values `product_condition`, `order_status`, and `user_role`. Do not run `supabase/schema.sql` against the existing project; it is only a starter example and does not match the live schema.


## Catalogue des marques et familles de smartphones
Le dossier `catalog/` contient un sous-dossier par marque, un fichier `models.json` et un dossier `images/` prêt à recevoir les photos autorisées des appareils proposés. Le bloc « Explorez par marque » est affiché sur la page d’accueil. Les cartes du catalogue ne représentent pas du stock : seuls les produits publiés depuis Admin et présents dans Supabase sont vendus dans la boutique. Les listes de familles sont indicatives et ne prétendent pas couvrir chaque référence jamais commercialisée.
