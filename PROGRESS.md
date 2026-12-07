# Size Passport Project Progress & Recent Changes

This file serves as a memory log of the most recent modifications and active changes made in the **Size Passport** project workspace to help the agent system maintain context across sessions.

---

## 🌐 Shopify Storefront Network Access Declaration (Dec 7, 2026)
* **Requirement:** Declared storefront network access (`allowed_sources` & `allowed_navigation_hosts`) ahead of the December 8, 2026 Shopify App Store compliance deadline for apps using Theme App Extensions.
* **Configuration:**
  * Updated Dev Dashboard app version **Network access** settings and synchronized [`shopify.app.toml`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/shopify.app.toml) with `[network_access]`:
    * `allowed_sources`: `["https://exasoootadlqxphpswua.supabase.co"]` (widget data, auth, and analytics requests from the storefront).
    * `allowed_navigation_hosts`: `["exasoootadlqxphpswua.supabase.co"]` (Supabase Google OAuth redirect from the storefront widget to avoid Shopify's exit interstitial).
* **Maintenance Note:** If the Supabase project URL changes, or if any new storefront external API, WebSocket (`wss://`), CDN, or Google Fonts are added to `frontend/` or the theme app extension, update `[network_access]` in `shopify.app.toml` and release a new app version.

---

## 🔒 Shopify IP Allowlist Compliance (Nov 19, 2026)
* **Requirement:** Enabled mandatory Shopify Dev Dashboard **IP Allowlist** enforcement ahead of the November 20, 2026 App Store deadline for public apps.
* **Configuration:** Added Render static outbound CIDR ranges (`74.220.51.0/24`, `74.220.59.0/24`) under **Dev Dashboard → SizePassport: AI Size Finder → Settings → IP allowlist**, enabled enforcement, and saved.
* **Verification:** Verified live Admin API functionality in production with no `403` errors. No application code changes were required (all Admin API calls originate from the Render backend at `https://size-passport.onrender.com`).
* **Maintenance Note:** Update the allowlisted CIDR ranges in Shopify Dev Dashboard if the Render web service region is ever changed or migrated to Dedicated Outbound IPs.

---

## 🎉 App Published & Review Fixes (Latest Milestone)
* **Status:** App has been approved and published on the Shopify App Store! (https://apps.shopify.com/sizepassport)
* **Frontend Bug Fixes (Widget):**
  * Fixed silent crashes when shopify variants did not match DB size configurations by correctly falling back to the Wizard mode.
  * Added `type="button"` strictly to all widget buttons so it doesn't accidentally trigger the merchant's "Add to Cart" form and reload the page.
  * Fixed theme clipping issues by isolating Tailwind styles and scoping portals using a `.size-passport-wrapper` with `display: contents` to avoid breaking Radix UI's absolute positioning logic.
* **Backend Bug Fixes (Admin):**
  * Fixed a bug where `PRODUCTS_UPDATE` webhooks were silently overwriting manually configured product categories back to "Top". Now respects `data_source === 'MANUAL'`.
  * Implemented an advanced `sort_order` algorithm to properly sort `WxL` format sizes (like 29x30) by dynamically scaling them (e.g. 29030) instead of grouping them randomly.
  * Refactored the category dropdown state to use Optimistic UI pattern, preventing UI flickering when the form is submitting.
* **Marketing Website:** Updated all "Install" placeholder links to point to the live App Store URL.

---

## 🛠️ Uncommitted Active Changes (Current Workspace)

### 1. Frontend & Widget UI Enhancements (`frontend/src/`)
* **[`ManualMeasurementsStep.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/components/profiler/ManualMeasurementsStep.jsx) & [`SmartProfiler.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/components/SmartProfiler.jsx):**
  * Added multi-language support (i18n) for the manual body measurement entry screen across 11 languages (EN, TR, FR, IT, ES, NL, PT, SV, DA, JA, KO).
  * Fixed an issue where the manual entry button text was hidden inside the Shopify iframe by removing restricted responsive Tailwind classes (`hidden md:inline`).
  * Implemented dynamic unit system detection based on the merchant's dashboard configuration (`product.shops.unit_system`). The form now correctly prompts for and accepts either Metric (cm) or Imperial (in) inputs.
  * Added background normalization to silently convert Imperial (in) inputs into Metric (cm) before saving, ensuring perfect compatibility with the AI size engine.

* **[`WidgetApp.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/WidgetApp.jsx) & [`main.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/main.jsx):** 
  * Refined size recommendation button layout. Added support for desktop & mobile specific scaling and alignment overrides.
  * Fixed a critical frontend runtime crash: replaced Node-style dynamic `require('./lib/utils')` call in `bestSizeResult` useMemo with ES static `import { detectProductCategory } from './lib/utils'` to prevent browser crash and disappearing analyze modal screen.
* **[`FitAnalyzer.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/components/FitAnalyzer.jsx), [`SmartProfiler.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/components/SmartProfiler.jsx) & [`FeedbackSliders.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/components/profiler/FeedbackSliders.jsx):**
  * Enhanced styling, responsive padding/margins, and smoother slider animations.
* **[`useSmartFit.js`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/hooks/useSmartFit.js):**
  * Integrated additional state handling to support dynamic custom alignment & scaling options passed from Shopify block settings.

### 2. Size Engine Algorithms (`frontend/src/lib/`)
* **[`size-engine.js`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/lib/size-engine.js):**
  * Reverted back to the original algorithm structure, but implemented a critical fix: added automatic measurement normalization (`normalizeMeasurements`) for both user profile measurements and product size measurements at the beginning of `calculateAIFitScore`. This fixes mismatched unit scales (e.g. comparing side-to-side half circumference against full circumference) that caused the AI engine to recommend extremely large sizes (like XL) for S-size profiles.
  * Added fallback calculation for `clean.waist` under top category in `normalizeMeasurements` to align with the unit test expectations.
  * **Tie-Breaker Rule inside `predictBestSize`:** Kept the original committed fit preference penalty formulas exactly as they were, but updated the size selection loop in `predictBestSize`. If two sizes (e.g. XS and S) tie with the same highest score (e.g. 100), and the user's fit preference is `'loose'`, the tie-breaker correctly selects the larger size (S) rather than defaulting to the smaller one.
* **[`size-engine.test.js`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/lib/size-engine.test.js):**
  * Reverted back to its original committed version and verified that all 6 tests pass successfully.

### 3. Shopify App & Backend (`size-passport-app/`)
* **[`app._index.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/app._index.jsx):**
  * Added a search component to search for Shopify synced products by name, directly filter inventory, and prevent layout shifting.
  * Added an automatic product synchronization system using Shopify GraphQL Admin API. Merchants can now click the **"Sync Products from Store"** button on the dashboard to sync all existing products from their store at once, complete with status banners (success/error messaging).
* **[`app.products.$id.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/app.products.%24id.jsx):**
  * Introduced a size order weight map (`sizeOrderMap`) during database upserts. Automatically assigns correct `sort_order` values (e.g., XS = 2, M = 4, XL = 6) to sizes rather than defaulting to 0.
  * Added frontend and backend normalization to force all size labels (e.g., "s", "M ", "L") to be saved and requested as uppercase and trimmed (e.g., "S", "M", "L"). This prevents duplicate entries of the same size with different capitalization.
* **[`webhooks.products.create.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/webhooks.products.create.jsx) & [`webhooks.products.update.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/webhooks.products.update.jsx):**
  * Optimized webhook event handlers for more robust product synchronization.
* **[`schema.prisma`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/prisma/schema.prisma):**
  * Tidied up spacing, removed obsolete comments, and formatted schemas.

### 4. Shopify Theme App Extension Block
* **[`size_passport.liquid`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/extensions/size-passport-block/blocks/size_passport.liquid):**
  * Exposed extensive customizations in theme editor: `show_recommendation` checkbox, mobile/desktop button scale ranges (`cta_scale`, `cta_scale_mobile`), custom padding/margin controls, and mobile alignment rules (`cta_align_mobile`).
  * Injected variant datasets as JSON attribute string to widget root element.

### 5. Custom Agent Profiles (`.gemini/agents/`)
* **[`shopify-agent.json`](file:///Users/beratmusayucel/Desktop/size-passport/.gemini/agents/shopify-agent.json):**
  * Created a new agent definition (`shopify_expert`) specialized in Shopify GraphQL/REST Admin APIs, webhook ingestion, and Liquid Theme App Extensions.

### 7. Analytics Dashboard & Real-time Event Tracking (`app.analytics.jsx` & `WidgetApp.jsx`)
* **[`app.analytics.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/app.analytics.jsx) (NEW):**
  * Built a soft pastel UI "Analytics & Metrics" dashboard for store owners displaying:
    * **Top 3 KPI Grid:** `AI Recommendations` (`recommendation_shown`), `AI-Assisted Cart Adds` (`add_to_cart_with_ai`), and `Cart Conversion Rate`.
    * **80/20 Vertical-Split Full-Width Card:** `ESTIMATED RETURNS SAVED` (`items prevented` calculated via 28% apparel size return benchmark) with return reduction rates and fit confidence stats in the top 80% section, and the industry benchmark note in the bottom 20% strip with extra breathing room (`marginBottom: 14px`).
    * **Visualizations:** Size Distribution progress bars (`recommended_size` breakdowns) and a Recent Shopper Activity live table (`profiler_opened`, `recommendation_shown`, `add_to_cart_with_ai`).
* **[`app._index.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/app._index.jsx) & [`app.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/size-passport-app/app/routes/app.jsx):**
  * Integrated navigation tab switcher (`📦 Products & Size Charts` vs `📊 Analytics & Return Metrics`) and Shopify Admin sidebar links.
* **[`WidgetApp.jsx`](file:///Users/beratmusayucel/Desktop/size-passport/frontend/src/WidgetApp.jsx):**
  * Implemented multi-layered event tracking for `profiler_opened`, `recommendation_shown`, and `add_to_cart_with_ai` / `add_to_cart`.
  * Added robust interceptors for form submit, `button[name="add"]` / `.add-to-cart` clicks, `window.fetch` (`/cart/add.js`), and `XMLHttpRequest.open` (`/cart/add`) with 2-second throttling to ensure reliable tracking across modern Shopify themes (Dawn, Horizon, etc.) without exiting early on uninitialized AI profiles.
* **Supabase Security & RLS (`analytics_events`):**
  * Created `SELECT` RLS policy (`Allow public select on analytics_events`) so `app.analytics.jsx` (using `SUPABASE_ANON_KEY`) can read events and calculate metrics.

---

## 📜 Recent Commits

* **`2b2c9c1`**: feat: Enhance size passport block with customizable CTA settings and alignment options
* **`82d3741`**: feat: Enhance feedback sliders with improved styling and layout
* **`08e09cf`**: feat: initialize size-passport app with essential configurations and dependencies
* **`f8cc9f9`**: feat: implement modular multi-step sizing profiler with dynamic brand and category filtering
* **`d276f52`**: feat: Implement Smart Fit feature with user profile integration and measurement normalization

---

## ⚠️ Important Workspace Instructions
* Always run `cd frontend && npm run build` after making changes to the `frontend/` directory to rebuild production assets used by the Shopify theme extension block.
* Always run `git status` before completing a task.
