---
archive_id: royaltechbd-5028
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5028
title: 'Royal Property Listing: Build a Complete Real Estate Portal on WordPress Without
  Google Maps Fees'
slug: royal-property-listing
language: en
status: publish
published_at: '2026-12-02T12:18:02'
published_at_gmt: '2026-12-02T06:18:02'
modified_at: '2026-12-02T12:35:37'
modified_at_gmt: '2026-12-02T06:35:37'
original_url: https://www.royaltechbd.com/royal-property-listing/
author: S M Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- Bangladesh Real Estate
- bKash Property Booking
- Elementor Real Estate
- OpenStreetMap Property Search
- Property Showcase Plugin
- Real Estate WordPress Plugin
- Royal Property Listing
content_hash: 0bcc6a08d6552fbd96af49199eadfca772d8b82805328bc507d9d6db4f8a6ce4
archived_at: '2026-12-02T20:23:56.758778+00:00'
---

Picture a homebuyer browsing a developer’s website on their phone at 10 PM. They aren’t searching by US ZIP codes or square-meter benchmarks. They want to narrow down an *Ongoing* 3-bedroom flat in Gulshan or Uttara under **৳ 1.85 Cr**, compare a plot measured in **Katha**, inspect the neighborhood on a map that doesn’t fail with a *“For Development Purposes Only”* Google watermark, and message the sales executive on WhatsApp before closing the tab.

If you have ever tried forcing a typical Western MLS/IDX WordPress plugin to handle that workflow, you already know the friction: broken comma formatting (`8,500,000` instead of `85,00,000` or `85 Lakh`), missing Bangladeshi administrative tiers, mandatory Google Maps billing cards, WooCommerce checkout bloat just to accept a booking token, and rigid templates that clash with your client’s theme.

**Royal Property Listing** (`v26.12.01.5`), engineered by **Royal Technologies**, replaces those workarounds with a standalone, theme-agnostic WordPress real estate engine built specifically around how Bangladesh developers, builders, and property agencies actually sell—while giving agencies full white-label control.

![Royal Property Listing WordPress Real Estate Plugin showing BDT Lakh/Crore pricing, Gulshan 2 Dhaka flat card, and OpenStreetMap pin clusters with bKash and Nagad token booking](https://www.royaltechbd.com/wp-content/uploads/2026/12/featured-royal-property-listing.jpg)
> **Built for Speed & Zero External Bloat:** No Google Maps API keys, no WooCommerce dependency, no Elementor requirement (yet 7 native Elementor widgets unlock automatically when Elementor is active), and zero external JS/CSS CDNs—Leaflet, MarkerCluster, Select2, DataTables, and SweetAlert2 all ship locally inside the plugin.

## Why Generic Real Estate Plugins Fall Short in Local Markets

Before diving into individual screens, here is where off-the-shelf property plugins typically break down compared to **Royal Property Listing**:

| Capability | Generic Real Estate Plugins | Royal Property Listing |
| --- | --- | --- |
| **Currency & Numbers** | Fixed `$` and 3-digit grouping (`18,500,000`) | **BDT (`৳`) default** with **Lakh / Crore shorthand** (`85 Lakh`, `1.85 Cr`), **BD comma** (`85,00,000`), or International format |
| **Land & Floor Units** | `sq ft` or `sq m` only | **`sq ft`**, **`Katha`**, **`Decimal`**, and **`Bigha`** selectable per setting or listing |
| **Location Hierarchy** | Free-text cities or US ZIP/States | Pre-loaded `bd-locations.json` covering **8 Divisions → 64 Districts → 1,033 Upazilas / Thanas** |
| **Interactive Maps** | Google Maps API key + credit card billing | **100% Free Local Leaflet + OpenStreetMap** with MarkerCluster and 4 tile themes |
| **Project Lifecycle** | Basic *For Sale* / *Sold* tags | Separate **Offer Statuses** (*For Sale, For Rent, Commercial Lease, Land Share*) & **Project Stages** (*Upcoming, Ongoing, Completed, Sold Out, Rented Out*) |
| **Booking & Token Money** | Stripe / PayPal / WooCommerce cart flows | Native **bKash**, **Nagad**, and **Bank Transfer (BEFTN/NPSB)** TrxID checkout & verification |
| **Admin UX** | Slow full-page reloads per listing edit | **Right Slide-Over Drawers** over DataTables with instant 1.5s SweetAlert2 saves |

## Four Core Workflows That Power the Plugin

### 1. Search & Filtering Tuned to Real Inventory

Nothing frustrates property buyers faster than picking a neighborhood from a dropdown only to hit *“0 properties found.”* Royal Property Listing solves this directly at the query layer (`RPL_Query`):

- **Data-Only Smart Dropdowns (`only_non_empty`):** Frontend search forms automatically hide Divisions, Districts, Upazilas, Property Types, Offer Statuses, Project Stages, and Bed/Bath choices that currently have zero published properties—preventing dead-end searches by default.
- **Dynamic Price & Spec Bounds:** Minimum/maximum price placeholders, Budget Range intervals, and Bedroom/Bathroom caps are computed dynamically from your actual published `rpl_property` inventory instead of hardcoded defaults.
- **Deep Keyword Matching (`_rpl_keywords`):** Buyers searching by project nickname, nearby landmark, or developer tag match across property titles, descriptions, dedicated Search Keywords, street addresses, project codes, taxonomy terms, and Bangladesh Division/District/Upazila names.
- **Three Search Bar Layouts:** Switch between **Classic Box Grid**, **Hero Pill Bar** (with optional Combined Location and Budget Range dropdowns), and **Compact Single Row**—preserving custom field visibility even across Property Archive redirects.

### 2. Zero-Cost OpenStreetMap Discovery & Side-by-Side Comparison

Serious buyers shortlist before they call. Royal Property Listing gives visitors interactive tools that keep them researching directly on your site:

- **Leaflet + OpenStreetMap (`[rpl_map_search]`):** Plot properties across four map styles—*OpenStreetMap Standard*, *CartoDB Positron (Clean Light)*, *CartoDB Dark Matter*, and *Humanitarian OSM*—complete with MarkerCluster grouping and live AJAX filtering without paying a single taka to Google Cloud.
- **Favorites, Compare & Saved Searches:** Visitors and logged-in users can bookmark **Favorites**, launch a **Compare** view analyzing up to **4 properties side by side** across price, specs, stage, and area, and save search criteria for email alerts.
- **Rich Single Property View:** Every listing page combines a thumbnail-strip photo gallery, overview specifications (bedrooms, bathrooms, area, floor level, total floors, facing, parking, handover date), amenities checklist, video tour embed, brochure PDF download, embedded location map, and assigned agent profile.

### 3. Converting Views into WhatsApp Conversations & Token Bookings

In Bangladesh real estate, speed to first conversation closes deals. Every property page and agent profile embeds frictionless conversion paths:

- **Smart WhatsApp Integration:** Pre-fills buyer messages automatically with `{title}`, `{url}`, and `{price}` templates so sales agents know instantly which flat or plot the prospect is inquiring about.
- **AJAX Inquiry & Site-Visit Forms:** Buyers submit *Price & Brochure Inquiries* or *Schedule Site Visit* requests without reloading the page. Leads flow into a DataTables **Leads & Inquiries** inbox with status tracking and CSV export.
- **Built-In bKash, Nagad & Bank Transfer Checkout:** Enable **Booking / Token Money** directly on single property pages. Buyers view your Merchant/Personal **bKash**, **Nagad**, or **Bank Transfer** details and submit their **Transaction ID (TrxID)** or bank reference for admin verification.
- **Optional Frontend Submissions & Paid Packages:** Running a multi-agent portal? Toggle frontend property submission (`[rpl_submit_property]`), member dashboards (`[rpl_dashboard]`), and paid listing packages with admin approval queues.

### 4. Slide-Over Agency Backend, Elementor Widgets & White-Labeling

Managing dozens of units shouldn’t feel like editing 50 blog posts in separate browser tabs:

- **Right Slide-Over Drawers:** Create and edit Properties, Agents, Agencies/Offices, Listing Packages, Leads, and Payments inside right-hand slide-over panels while keeping your DataTables list visible underneath.
- **Theme-Agnostic + 7 Native Elementor Widgets:** Works seamlessly on any WordPress theme via **10 shortcodes**. When **Elementor** is active, **7 dedicated widgets** register automatically with Royal `#82bcfd` editor branding.
- **Live CSS Color Customizer & White-Label Rename:** Adjust all **12 CSS color tokens** with a live card preview, and rebrand the plugin name, WordPress sidebar menu label, Plugins list row, author details, logo, and icon directly from **Settings → White-Label / Rename**.
- **Ed25519 v2.0 Licensing & Private Auto-Updates:** Protected by offline-resilient Ed25519 signature verification and seamless dashboard updates via RoyalAuth.

## Shortcodes & Elementor Toolkit Reference

| Shortcode | Elementor Widget | Purpose |
| --- | --- | --- |
| `[rpl_properties]` | **RPL Property Grid / List** | Responsive grid/list showcases filtered by type, offer status, project stage, or featured flag |
| — | **RPL Property Carousel** | Sliding property showcase for featured towers and recent launches |
| `[rpl_search]` | **RPL Property Search & Filter** | Classic Grid, Hero Pill Bar, or Compact Row filter with per-field show/hide & custom labels |
| `[rpl_map_search]` | **RPL OpenStreetMap Search** | Interactive Leaflet + MarkerCluster map explorer with live filters |
| — | **RPL Types & Project Stages** | Visual directory cards for Flat, House, Land, Upcoming, Ongoing, or Completed |
| `[rpl_agents]` / `[rpl_agencies]` | **RPL Agents & Team** | Showcase sales executives, branch offices, phone & WhatsApp contacts |
| — | **RPL Inquiry & Booking Form** | Embed property lead capture and bKash/Nagad/Bank token booking anywhere |
| `[rpl_favorites]`, `[rpl_compare]`, `[rpl_saved_searches]` | — | Visitor shortlist, 4-listing side-by-side comparison, and saved alert management |
| `[rpl_submit_property]`, `[rpl_dashboard]` | — | Optional frontend property submission, paid package checkout & member dashboard |

## Technical Snapshot

- **Plugin Version:** `26.12.01.5`
- **Compatibility:** WordPress `6.0+` (Tested up to `7.0`), PHP `8.0+`
- **Required Dependencies:** None (standalone; optional Elementor integration)
- **External UI CDN Calls:** Zero (Leaflet, MarkerCluster, Select2, DataTables, SweetAlert2 bundled locally)
- **License:** GPLv2 or later (Pro commercial license via RoyalAuth)

## Frequently Asked Questions

**1. Do I need Elementor Pro or WooCommerce to use Royal Property Listing?**  
No. The plugin runs 100% standalone with its own custom post types (`rpl_property`, `rpl_agent`, `rpl_agency`), theme-agnostic templates, and 10 shortcodes. When Elementor (Free or Pro) is active, 7 dedicated RPL widgets register automatically.

**2. Is a Google Maps API key required for property maps?**  
Not at all. All property maps, coordinate pickers, and clustered map searches run locally on **Leaflet.js + OpenStreetMap**, eliminating Google Maps billing accounts and API quota limits.

**3. Can buyers pay booking money through bKash or Nagad without WooCommerce?**  
Yes. Configure your Merchant or Personal bKash, Nagad, and Bank Transfer details under **Settings → bKash / Nagad / Bank**, and buyers can submit their Transaction ID (`TrxID`) directly from single property pages for admin verification in the Payments inbox.

**4. Can agencies rebrand the plugin under their client’s or company’s name?**  
Yes. Under **Settings → White-Label / Rename** and **Settings → Colors**, you can rename the plugin, change the WordPress admin sidebar menu label and icon, set custom author details, and adjust all 12 CSS color tokens with a live preview.

[Pricing & Features (৳2,500)](https://www.royaltechbd.com/plugins/royal-property-listing/)
[Order Royal Property Listing](https://www.royaltechbd.com/orderquery/?productservice=Royal%20Property%20Listing%20-%20Lifetime%20License%20%28%2420%20%2F%20%E0%A7%B32%2C500%29)
