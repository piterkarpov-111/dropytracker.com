# Privacy Policy — Dropy Price Tracker

**Effective Date:** November 28, 2026  
**Extension ID:** `gmkljnmaimehcnginddelcanpjnfdecp`  
**Developer:** Matreshka DEV (`piterkarpov@gmail.com`)

Dropy ("we", "our", or "the extension") is built on a strict **Privacy-First** principle. We only access the product pages you explicitly choose to track, and we never sell, rent, or monetize your personal data or browsing history.

## 1. Local Mode by Default (No Account Required)
By default, Dropy operates in **Local Mode**. Your tracked products, price history, custom tags, and preferences are stored locally inside your browser using `chrome.storage.local`. You can use all core features without creating an account or providing an email address.

## 2. Optional Cloud Sync (Google Sign-In)
If you optionally choose to sign in with Google to synchronize your watchlist across multiple devices:
- We receive your basic Google account identifier and email address via Chrome's `chrome.identity` API solely to authenticate your session with our Supabase database.
- Your tracked product list (product URL, title, image URL, recorded price history, target alert rules, stock status, variant label, and custom tags) is stored securely under Row-Level Security (RLS) tied exclusively to your user ID.

## 3. How Product Price Checking Works
- **Active Tab Extraction:** When you click "Track product from the page", Dropy reads the product title, price, currency, image, stock status, and selected variant from the current page.
- **Background Price Checks:** At your configured interval (every 1 to 8 hours), Dropy fetches only the specific product URLs in your active watchlist to check for price drops or restocks.
- **No General Browsing History Collection:** Dropy does **not** record, transmit, or analyze your general web browsing history, search queries, checkout forms, or unrelated tabs.

## 4. Anonymous Parser Diagnostics & Telemetry
To maintain compatibility when online stores change their HTML layout:
- Dropy logs minimal anonymous usage events (such as extension install, panel open, or product count) associated with a random pseudonymous `device_id`.
- If price extraction fails on a store or you click *"Wrong price?"*, Dropy sends a throttled diagnostic event containing **only the store's domain name** (for example, `example.com`) and error category (such as `timeout` or `price_not_found`) — **never** full URLs, query parameters, or personal data.
- Dropy periodically downloads declarative CSS selector rules (`site_rules`) to keep store parsing accurate without executable remote code.

## 5. Chrome Web Store Limited Use Disclosure
Dropy's use and transfer of information received from Google APIs adheres strictly to the **Chrome Web Store User Data Policy**, including the **Limited Use** requirements:
- We **never** sell user data to third parties, data brokers, or advertisers.
- We **never** inject advertisements, popups, or affiliate tracking links.
- We **never** use data for creditworthiness, lending, or personalized ad targeting.

## 6. Data Retention, Export & Deletion
- **Local Data:** Remove individual items inside Dropy or uninstall the extension at any time to erase all `chrome.storage.local` data immediately.
- **Cloud Sync Data:** Delete any synced item inside Dropy to remove it from Supabase immediately, or email **piterkarpov@gmail.com** to request complete deletion of your synced account data.

## 7. Contact
For privacy questions or data deletion requests, contact: **piterkarpov@gmail.com**.
