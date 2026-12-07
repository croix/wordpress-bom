=== PoorVida BOM & Stock Manager ===
Contributors: poorvida
Tags: woocommerce, bill of materials, inventory, manufacturing, stock management
Requires at least: 6.5
Tested up to: 7.0
Requires PHP: 8.1
WC requires at least: 8.5
WC tested up to: 10.9
Stable tag: 2.1.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Bill-of-materials and component-level stock management for WooCommerce: made-to-order consumption, manufacture orders, and a full stock ledger.

== Description ==

PoorVida BOM & Stock Manager adds recipe-based inventory to any WooCommerce store where finished products are built from shared raw materials — blank goods that are both sellable products and consumable components, customizable products that consume different materials depending on the options a customer picks, and in-house manufactured designs assembled ahead of time in batches.

**Components are WooCommerce products.** Nothing lives in a parallel system: a raw material is just a product flagged as a component, hidden from the storefront if it isn't meant to be sold on its own.

**Bills of Materials (BOMs)** attach a recipe of components to a product. A line can be unconditional ("always consume this"), tied to a variation attribute ("only when Straw = Upgraded"), or tied to an add-on field from a product-options plugin ("only when Add Stickers = Yes") — so a new material (a new color, a new upgrade) is a new BOM line, never new code.

**Made-to-order products** consume their BOM automatically when an order is placed, and restore it automatically on cancellation or a restocking refund — always from a per-order snapshot taken at sale time, never by re-resolving the current BOM, so editing a recipe later can never corrupt an old order's numbers. The storefront shows a live "buildable" stock count computed from on-hand component stock, and blocks add-to-cart for any specific option combination that's short a component.

**Manufacture Orders** batch-convert components into a finished-good listing — for example, 12 blank tumblers and a batch of glitter become "Pink Glitter Tumbler" with a stock of 12 — and are fully reversible, restoring components from a build-time snapshot (with an optional per-component "scrap" flag for materials that can't be recovered, like cured epoxy).

**Every stock change is ledgered.** Receiving, cycle counts, manual adjustments, order consumption, refund restoration, and manufacture builds/reversals all pass through one row-locked stock service and write an audit-trail row — nothing moves stock silently.

**Also included:**

* A dedicated "BOM & Stock" admin menu: Component Inventory (receive / cycle count / adjust, all in one screen), Manufacturing (create, complete, and reverse manufacture orders), Reports (buildable stock, low stock, margin, component usage, full ledger), an in-app Guide with screenshots for every screen, an Endpoints reference page, and Settings.
* Nested BOMs — a manufactured batch can itself be used as a component ("sub-assembly") in another product's recipe.
* CSV import/export for BOMs, keyed by SKU.
* A REST API and WP-CLI commands (`wp wcbom seed`, `wp wcbom audit`, `wp wcbom recompute`, `wp wcbom import`) for scripting and recovery.
* A low-stock digest email, sent on a schedule you control.
* Optional BOM-derived shipping weight and per-option price surcharges for customizations, stacking automatically as components are added.
* Full HPOS (High-Performance Order Storage) compatibility, and works with both the block-based and classic shortcode checkout.

= Recommended companion plugins =

Not required, but this plugin is designed to work well with:

* **Variation Swatches for WooCommerce** — visual swatches for color/style variation attributes.
* **Extra Product Options for WooCommerce (ThemeHigh)** — text personalization, upgrades, and file uploads, wired into add-on-conditional BOM lines.

A dismissible notice offers one-click install/activation for either if they aren't already active.

== Installation ==

1. WooCommerce must be installed and active.
2. Download the plugin zip from the **[Releases page](https://github.com/croix/wordpress-bom/releases/latest)** — the file named `pv-bom-stock-X.Y.Z.zip` under that release's Assets. **Do not use GitHub's green "Code" → "Download ZIP" button or a "Source code (zip)" link** — those download the raw, un-built source and are missing required files (the plugin will fail to activate, throwing a fatal error).
3. Install that zip through the Plugins screen (Plugins → Add New → Upload Plugin), or upload its extracted contents to `/wp-content/plugins/pv-bom-stock`.
4. Activate the plugin.
5. Go to **BOM & Stock** in the admin menu. If you'd like to explore with sample data first, run `wp wcbom seed` (WP-CLI) or use the "Install sample products" prompt on the Component Inventory screen when no components exist yet.
6. Flag a product as a component (and set its unit) on its own edit screen, then attach a Bill of Materials to any product you want to build from components, on that product's "Bill of Materials" tab.

== Frequently Asked Questions ==

= Does this replace WooCommerce's own inventory management? =

No. Simple, standalone products you stock and sell directly still use WooCommerce's normal inventory tab exactly as before. This plugin adds a layer on top for products whose stock is *derived* — consumed from shared components, or built in batches — rather than tracked as an independent number.

= Can I add a new material (a new color, a new upgrade) without a developer? =

Yes. Every material is a BOM line keyed on a variation attribute or an add-on field value. Adding a new option to an existing product and a matching conditional BOM line is a merchant-level task, not a code change.

= Can choosing an option change the price? =

Yes, in two ways: price the option as a variation (native WooCommerce pricing, works out of the box), or attach a surcharge to a conditional BOM line so choosing that option adds to the price and consumes the component in one line. A BOM line should only ever use one of these, not both.

= What happens if a component runs out mid-checkout? =

Add-to-cart is blocked ahead of time for any option combination that's short a component. If an order is placed anyway (for example, a race between two simultaneous checkouts), consumption still proceeds — stock can go negative — and the order is flagged loudly for the merchant to reconcile, since refusing to fulfil an already-paid order is worse than a stock discrepancy.

= Is this compatible with High-Performance Order Storage (HPOS)? =

Yes, and with both the block-based and the classic shortcode checkout.

= Does this work with WooCommerce's Cost of Goods Sold feature? =

Yes. Enable WooCommerce's Cost of Goods Sold feature and check "Cost of Goods Sold from BOM" on a product's Bill of Materials tab, and its BOM cost feeds WooCommerce's own Analytics automatically — a made-to-order product prices from its live component costs (per variation, if the option chosen affects the recipe), and a manufactured product prices from what its most recent batch actually cost to build. Nothing is written to the product's own Cost field; leave the box unchecked to type a cost by hand instead.

= Do I have to use the vendors & purchase orders feature? =

No. It's off by default, and while it's off there's no Purchasing menu item and nothing else in the plugin changes — keep receiving/counting/adjusting stock manually exactly as before. Turn it on (BOM & Stock → Settings) whenever you want to track who you order components from and what's on its way; turning it back off hides the section again without losing any of its data.

== Changelog ==

= 2.1.1 =
* Maintenance: build tooling updated (@wordpress/scripts 37, @wordpress/env 12) and the admin screens' scripts rebuilt with it. No change to features or data.

= 2.1.0 =
* New: Profitability reports (BOM & Stock → Reports → Profitability) by product, by order, and as a trailing-12-month trend, with CSV export and REST routes. Revenue is net of refunds; lines with no recorded cost are counted separately, never as $0.
* New: each made-to-order or manufactured order line's unit cost is recorded once, at the moment stock is reduced, so later component price changes never rewrite past profit.
* Build tooling refresh (Node 24 for release builds, updated dev dependencies). No change to how the plugin's admin screens behave.

= 2.0.0 =
* Renamed the plugin (and its plugin slug/folder) to "PoorVida BOM & Stock Manager" / `pv-bom-stock`, to comply with WordPress.org's trademark policy on the word "WooCommerce" and its "wc" abbreviation ahead of a possible future wordpress.org submission. This is a breaking change: WordPress cannot auto-update across a folder rename, so existing 1.0.x installs must deactivate/delete the old `wc-bom-stock` plugin and install this version fresh from the Releases page — all data is stored in custom database tables and product/order meta, none of it tied to the plugin folder name, so nothing is lost by doing this.
* Fixed the plugin's text domain to match its new slug (`pv-bom-stock`), correcting a translation-loading mismatch flagged by the WordPress Plugin Check tool.

= 1.0.1 =
* If the plugin is ever installed from GitHub's raw "Download ZIP" source instead of the built release asset (which is missing required files and previously failed with a confusing fatal error), it now shows a clear explanatory notice instead.
* Installation instructions below now link directly to the Releases page and warn against GitHub's green "Code" button.

= 1.0.0 =
* Initial public release: BOM editor, order consumption/restoration, buildable stock, Component Inventory screen, Manufacture Orders, nested BOMs (manufactured sub-assemblies usable as components in other recipes), reports, CSV import/export, REST API, WP-CLI commands, low-stock digest, BOM-derived weight/surcharges, HPOS compatibility, WooCommerce Cost of Goods Sold integration, optional vendors & purchase orders, and a full in-app documentation/training Guide with contextual help on every screen.

== Upgrade Notice ==

= 2.1.0 =
Adds one new database table (order-line cost snapshots), created automatically on update. Safe to update directly from 2.0.0. Profitability reports cover orders placed after the update; earlier orders have no recorded cost.

= 2.0.0 =
Breaking: plugin renamed to PoorVida BOM & Stock Manager (slug pv-bom-stock). Deactivate and delete the old wc-bom-stock plugin, then install this version fresh from the Releases page — no data is lost (it lives in the database, not the plugin folder), but WordPress cannot auto-update across this rename.

= 1.0.1 =
No database changes; safe to update directly.

= 1.0.0 =
Initial public release.
