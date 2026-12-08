---
archive_id: royaltechbd-5057
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5057
title: 'BD Cities for WooCommerce: Fix Bangladesh Checkout Addresses & Area-Based
  Shipping'
slug: bd-cities-for-woocommerce
language: en
status: publish
published_at: '2026-12-08T14:08:17'
published_at_gmt: '2026-12-08T08:08:17'
modified_at: '2026-12-08T14:08:17'
modified_at_gmt: '2026-12-08T08:08:17'
original_url: https://www.royaltechbd.com/bd-cities-for-woocommerce/
author: Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- Bangladesh WooCommerce Shipping
- BD Cities for WooCommerce
- Dhaka City Outside Shipping
- Free WooCommerce Plugin
- WooCommerce Block Checkout Bangladesh
content_hash: 50c3ea493c8f7f1e28d4082525393f6896d816fadf0373a963748104becbbc67
archived_at: '2026-12-08T10:01:28.173942+00:00'
---

Ask any store owner shipping parcels across Bangladesh what breaks WooCommerce checkout most often, and the answer rarely involves payment gateways—it is messy address text. One customer types *“Mirpur-10”*, the next writes *“mirpur Dhaka”*, and another picks *“Dhaka”* even though their parcel is bound for Savar or Keraniganj. Flat-rate rules misfire, couriers ask for manual clarification, and store staff waste hours correcting orders before dispatch.

**BD Cities for WooCommerce**, released as a completely free and open-source GPL plugin by **Royal Technologies**, solves that checkout friction natively inside WooCommerce without bloating your store or locking your shipping logic into proprietary third-party tables.

![BD Cities for WooCommerce feature banner displaying Bangladesh checkout selector and Dhaka City vs Outside Dhaka shipping zones](https://www.royaltechbd.com/wp-content/uploads/2026/12/featured-bd-cities-for-woocommerce.jpg)

## **Two Checkout Architectures Depending on How You Charge Delivery**

Different Bangladesh merchants price delivery differently. A clothing brand might charge a single rate inside Dhaka Metropolitan City and another across Savar, Gazipur, and the rest of the country. A grocery or pharmacy store, meanwhile, often needs distinct delivery fees for Mirpur, Dhanmondi, Uttara, and Gulshan. BD Cities for WooCommerce supports both approaches through two switchable modes under **WooCommerce → BD Cities**:

| Capability | 2-Level Mode (District → City Dropdown) | 3-Level Mode (Area-Level Shipping Zones) |
| --- | --- | --- |
| **Checkout Flow** | Customer picks District/Zone, then selects from a searchable City/Thana dropdown | Outputs `City, District` directly inside WooCommerce State options |
| **Shipping Zone Granularity** | District or Dhaka City / Dhaka Outside split | Individual thana or upazila delivery fees using native WooCommerce Shipping Zones |
| **Block Checkout & Classic** | Searchable Select2/SelectWoo dropdown on Classic plus React-safe selector on Block Checkout | Native compatibility with Classic Checkout, Block Checkout & Cart Shipping Calculator |
| **Best Fit** | Nationwide eCommerce with flat Inside/Outside Dhaka or district-level shipping | Hyperlocal stores, dark stores, and merchants charging per-thana delivery rates |

In 3-Level Mode, you can expand only selected districts—such as Dhaka or Chattogram—so the checkout state list stays fast and concise instead of loading over a thousand options on every page view.

## **Five Built-In Bangladesh Presets Out of the Box**

Instead of forcing store administrators to build location trees from scratch, the plugin ships deduplicated data covering all 64 districts and more than 1,150 courier-ready cities, thanas, and sub-areas across five ready presets:

1. **65 Zones: Dhaka City + Dhaka Outside (Detailed Areas)** — Splits Dhaka into metropolitan zones vs. surrounding areas so you can assign separate rates for Inside Dhaka and Dhaka Outside cleanly.
2. **64 Districts: Dhaka Combined Detailed Areas** — Merges Dhaka locations under a single district alongside the remaining 63 districts.
3. **64 Districts: Dhaka Local Areas** — Keeps localized area granularity across Dhaka while maintaining standard 64-district grouping.
4. **64 Districts: Dhaka Metropolitan Thanas Only** — Limits Dhaka city selections strictly to metropolitan thanas.
5. **64 Districts Only (Standard City Text Input)** — Provides clean district selection while leaving city entry open.

## **Manage Custom Cities, Checkout Rules & Backups Without Touching Code**

Every courier network and hyperlocal merchant eventually encounters a neighborhood name, housing society, or industrial zone missing from standard lists. Under **WooCommerce → BD Cities → Cities & Districts**, store managers can add single locations or bulk-import multiple areas into any district, rename built-in or custom entries, hide irrelevant towns, or create custom districts and sub-zones. All edits live safely in the WordPress database and persist across plugin updates.

Beyond location management, **Mode & Checkout Settings** trims unnecessary checkout steps tailored to local buyers:

- **Country Focus:** Pre-select or lock checkout to Bangladesh so shoppers skip redundant country search fields.
- **Postcode Control:** Make Postcode/ZIP optional or hide it completely to reduce form abandonment.
- **Custom Labels & Field Ordering:** Rename District and City labels (including Bengali field titles) and adjust field priorities directly.
- **JSON Import & Export:** Back up custom cities and checkout configurations or migrate them across staging and production stores in seconds.

## **Built for Modern WooCommerce Infrastructure**

BD Cities for WooCommerce declares full compatibility with **High-Performance Order Storage (HPOS)** and **WooCommerce Cart/Checkout Blocks**, includes autocomplete on the Admin Order Edit screen for phone-order entry, provides Bengali (`bn_BD`) localization files, and receives automatic updates straight from GitHub Releases.

Visit the [BD Cities for WooCommerce plugin page](https://www.royaltechbd.com/plugins/bd-cities-for-woocommerce/) for full documentation or download the latest release directly from [Royal Technologies on GitHub](https://github.com/Royal-Technologies/BD-Cities-for-WooCommerce/releases/latest/download/bd-cities-for-woocommerce.zip).

[Download BD Cities for WooCommerce (Free)](https://github.com/Royal-Technologies/BD-Cities-for-WooCommerce/releases/latest/download/bd-cities-for-woocommerce.zip)
[Plugin Details & Guide](https://www.royaltechbd.com/plugins/bd-cities-for-woocommerce/)
