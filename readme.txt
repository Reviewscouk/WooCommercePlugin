=== REVIEWS.io for WooCommerce ===
Contributors: Reviewscouk
Tags: Reviews, Seller Ratings, Google Reviews, Company Reviews, Stars in Adwords
Author URI: https://www.reviews.io
Requires at least: 5.7
Tested up to: 7.2
Requires PHP: 7.4
Stable Tag: 1.6.0
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

REVIEWS.io, helps eCommerce merchants to collect & display verified product and company reviews. A Google Licensed partner.

== Description ==

REVIEWS.io, helps eCommerce merchants to collect & display verified product and company reviews. As a Google Licensed partner, they can [get stars displayed in Google Ads and Google Shopping](https://www.reviews.io/front/google-seller-ratings#:~:text=REVIEWS.io%20is%20an%20official,each%20country%20you%20operate%20in.&text=Meet%20the%20requirements%20sooner%20by,with%20our%20Review%20Booster%20feature.) to help merchants stand out against competitors by displaying authentic review content on browsers' first point of contact: Google.

They [integrate with 1000s of tech & eCommerce platforms](https://www.reviews.io/front/integration-library), meaning that merchants can combine their existing MarTech stack with REVIEWS.io to offer a seamless customer experience. 

The REVIEWS.io WooCommerce plugin seamlessly integrates reviews into WordPress online stores. Our user-centric approach enables merchants to add their product catalog to REVIEWS.io Data Feeds and conveniently access REVIEWS.io widgets within their WordPress accounts.

[youtube https://www.youtube.com/watch?v=lRwHFJ8rXi8]

**Watch Platform Demonstration**
<a href="https://www.youtube.com/watch?v=lRwHFJ8rXi8" target="_blank">https://www.youtube.com/watch?v=lRwHFJ8rXi8</a>

### REVIEWS.io: A Feature-rich Review Solution: 

**User-Generated Content (UGC) -** Enhance your UGC collection by requesting photo or video reviews in your review invites. [Make your UGC Shoppable](https://blog.reviews.io/post/combine-manage-ugc-into-shoppable-galleries) by adding your Product Catalog to the DataFeed within the WooCommerce Plugin. This allows your review content to convert by tagging the product mentioned in the review to direct them to the Product Page.   

**Reputation Manager -** To ensure a consistent reputation across different third-party review platforms, utilize REVIEWS.io’s [Reputation Manager Tool](https://www.reviews.io/front/reputation-management) to send a portion of review invitations specifically to these platforms. This approach enables you to manage your online presence by maintaining a uniform review rating across platforms like Trustpilot, Facebook, and Google Local.

**Review Attributes -** Create strong customer profiles and help browsers make more informed purchasing decisions by [displaying attributes](https://blog.reviews.io/post/how-to-make-review-attributes-work-for-your-brand-with-our-6-top-use-case-examples) next to the product reviews. For example, a clothing company may showcase whether the item was ‘true-to-fit’ to help to convert browsers into buyers. Simply connect your Product Catalog to the data feed within your WordPress dashboard at the settings for the REVIEWS.io WooCommerce plugin.

**Influence.io -** A REVIEWS.io company, which is a platform that allows eCommerce merchants to add a [loyalty program](https://www.influence.io/) to their website. Influence.io offers an earn & rewards points system, a referrals program, loyalty tiers, and create an affiliate marketing program.

### PRICING OUTLINE

Our contracts are on a monthly basis meaning you are not tied into any long-term commitments. You can upgrade or downgrade our plan tiers to suit your business needs. Check out our [pricing plans](https://www.reviews.io/front/pricingplans). 

[Switching from an existing review provider](https://www.reviews.io/front/trustpilot-alternative-new)? No problem. Easily import your existing reviews onto REVIEWS.io. 

### INSTALLATION

[youtube https://www.youtube.com/watch?v=e0zNrqDQRC8]

**Watch Installation Demonstration**
<a href="https://www.youtube.com/watch?v=e0zNrqDQRC8" target="_blank">https://www.youtube.com/watch?v=e0zNrqDQRC8</a>

Need more support? Our article outlines how simple it is to install the WooCommerce X REVIEWS.io plugin.

Read more about our WooCommerce Plugin here: [https://support.reviews.io/en/articles/3203716-woocommerce-plugin](https://support.reviews.io/en/articles/3203716-woocommerce-plugin)

### DEVELOPMENT 

Checkout the REVIEWS.io Changelog which outlines all of the feature updates & releases in one space [https://www.reviews.io/updates](https://www.reviews.io/updates)


== Screenshots ==
1. Google Seller Ratings
2. Google Shopping
3. Reputation Manager
4. Product Reviews
5. Shoppable UGC
6. Review Attributes
7. Widget Editor
8. REVIEWS.io Widgets
9. REVIEWS.io Integration


== Changelog ==
= 1.6.0 =
* Update - Compatibility with WordPress 7.2
* Fix - Product feed cron frequency now falls back to daily and reads the scheduled event
* Fix - Structured data and widget scripts now escape product names, descriptions and brands correctly
* Update - Settings are sanitized when saved
* Update - Color picker files are now bundled with the plugin instead of loaded from a CDN
* Update - Text domain, function and class names now use the plugin prefix
* Update - WooCommerce is now declared as a required plugin
* Fix - Saving settings no longer clears options that are not on the submitted form
* Fix - Nuggets widget no longer turns on after saving the settings page without changes
* Fix - Footer custom script now runs on every theme (previously only Storefront, and shown as text)
* Fix - Legacy product reviews widget only shows when no Polaris widget placement is set
* Fix - Widget configs containing characters such as && or > no longer stop the widget loading
* Note - The REVIEWSio_description and REVIEWSio_brand filters now receive plain text instead of HTML-escaped text

= 1.5.9 =
* Fix - Verify the product feed URL is reachable before registering it, to avoid failures from firewalls or broken permalink rewrites
* Fix - Report sync failures to REVIEWS.io so issues can be diagnosed without merchants needing to share logs

= 1.5.8 =
* Fix - Catch errors when syncing settings to REVIEWS.io

= 1.5.7 =
* Fix - Prevent fatal error when the `page` URL parameter is malformed (e.g. submitted as an array).

= 1.5.6 =
* Fix - Prevent cron from corrupting refund records into shop_order when HPOS is enabled.

= 1.5.5 =
* Fix - Rollback product feed changes.

= 1.5.4 =
* Fix - Update all product property access to use methods.

= 1.5.3 =
* Fix - Prevent occasional PHP warnings during scheduled tasks (wp-cron) by setting request checks in admin.

= 1.5.2 =
* Fix - Fixed a bug related to not accepting certain values in Invitation Recency limit.

= 1.5.1 =
* Update - Add option to limit order processing to most recent orders and set the number of days to limit to.

= 1.5.0 =
* Update - Add native support for WooCommerce Global Unique ID field in feed.

= 1.4.4 =
* Fix - Check for woocommerce in getProduct

= 1.4.3 =
* Fix - Fixed a bug in product feeds causing certain characters to be encoded

= 1.4.2 =
* Fix - Switched output method for product feed file

= 1.4.1 =
* Fix - Fallback to wc_get_product if global $product variable is incorrect.

= 1.4.0 =
* Update - Add support to show default Reviews tab instead of Polaris.

= 1.3.10 =
* Fix - Fix invalid Javascript formatting for Write Review button in Polaris.

= 1.3.9 =
* Update - Added AI Summary option to Product Reviews widget settings.

= 1.3.8 =
* Fix - Hotfix for Product Reviews widget, SKU parameter not working when using full custom settings.

= 1.3.7 =
* Fix - Fix Polaris shortcode to not print at the top of the screen.

= 1.3.6 =
* Fix - Change Carousel Widget to an inline script instead of returning a script in the shortcode.

= 1.3.5 =
* Fix - Carousel default styles not working.

= 1.3.4 =
* Fix - Changed escaping on rich snippet url to ignore HTML entities.

= 1.3.3 =
* Fix - Remove excessive escaping on user custom javascript config and move a few advanced Product Review Widget configuration options to correct tab on widget settings page.

= 1.3.2 =
* Fix - Fix invalid escaping on server-side rich snippets.

= 1.3.1 =
* Fix - Fix ternary on image array index zero used on escape functions.

= 1.3.0 =
* Fix - Remove escaping around footer and rating snippet script actions.

= 1.2.9 =
* Fix - Add nonce for options page and clean SVN tags.

= 1.2.8 =
* Fix - Security updates.

= 1.2.7 =
* Fix - Match custom attribute headers to columns.

= 1.2.6 =
* Update - Add support for WooCommerce Google Product Feed plugin GTIN attribute in the product feed.

= 1.2.5 =
* Fix - Fix pill buttons causing JavaScript errors.

= 1.2.4 =
* Fix - Hotfix for product feed custom attributes undefined indexes.

= 1.2.3 =
* Fix - Hotfix for hide empty stars option on rating snippet.

= 1.2.2 =
* Fix - Product feed refactoring which includes ability to process via cron job, unify multi-language settings and added option to hide empty stars on rating snippet.

= 1.2.1 =
* Fix - Product reviews widget bug fixes.

= 1.2.0 =
* Update - Drag and drop REVIEWS.io widgets directly into Elementor built pages, using the Elementor editor.

= 1.1.0 =
* Update - Add options to add custom hooks for Rating Snippet widget and footer scripts.
* Dev - Modularise plugin directory structure.

= 1.0.5 =
* Add support for WooCommerce High-Performance Order Storage (HPOS) tables

= 1.0.4 =
* Add support for managed product attributes in the product feed

= 1.0.3 =
* Add an option to show custom script in WooCommerce collection pages in the Header and Footer scripts section

= 1.0.2 =
* Add "Header and Footer" scripts section in REVIEWS.io Widgets tab

= 1.0.1 =
* Add "Listen for Changes" option in the Rating Snippet widget.

= 1.0.0 =
* Refreshed the plugin with a visually enhanced and user-friendly interface in this update. The UI has been revamped to match our branding, providing a seamless and cohesive experience for users.

* New Widgets Added: Implmented our latest widgets to the plugin, offering enhanced functionality and customization options for users to enrich their websites with a wide range of widgets available. Easily switch between saved widgets from our REVIEWS.io editor directly in the plugin.

* Bug Fixes and Enhancements: Addressed known issues and made various enhancements to further refine the plugin's functionality.

= 0.5 =
* Tested for compatibility with WordPress and WooCommerce.

= 0.3 =
* Option names updated to prevent conflict with other plugins
