---
archive_id: royaltechbd-5025
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5025
title: 'Royal Hotel Booking: Turning WordPress Into a Direct-Booking PMS Without OTA
  Commissions'
slug: royal-hotel-booking
language: en
status: publish
published_at: '2026-12-02T12:15:13'
published_at_gmt: '2026-12-02T06:15:13'
modified_at: '2026-12-02T12:15:13'
modified_at_gmt: '2026-12-02T06:15:13'
original_url: https://www.royaltechbd.com/royal-hotel-booking/
author: S M Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- bKash
- Direct Hotel Booking
- Elementor
- iCal Sync
- Nagad
- Royal Hotel Booking
- Stripe
- WordPress Hotel Booking Plugin
- WordPress PMS
content_hash: 3d5476a94b399333caac04688fd7cb2533cd2503078d1a8bdfef90319d09ed48
archived_at: '2026-12-02T20:23:55.240729+00:00'
---

Online travel agencies fill empty rooms, yet paying 15% to 25% commission on every reservation quietly erodes hotel profitability—especially when repeat guests and social-media visitors are ready to book directly on your website. Unfortunately, most generic WordPress booking forms treat hotel rooms like simple appointment slots, leaving property managers juggling spreadsheets for physical room numbers, manually adjusting weekend or peak-season rates, and nervously refreshing Airbnb or Booking.com calendars to prevent double bookings.

**Royal Hotel Booking** (`v26.12.01`), engineered by **Royal Technologies**, bridges that gap by bringing true Property Management System (PMS) architecture natively into WordPress. Instead of stitching together half a dozen third-party add-ons, it pairs custom room and booking post types with normalized database tables, MySQL advisory-locked availability, multi-tier revenue rules, two-way iCal channel synchronization, local and global payment gateways, automated notifications, and five dedicated Elementor widgets.

![Royal Hotel Booking WordPress PMS featured editorial banner showing a sunlit luxury suite, availability calendar card, and direct booking highlights](https://www.royaltechbd.com/wp-content/uploads/2026/12/featured-royal-hotel-booking-en.jpg)

## **At a Glance: Architecture & Technical Profile**

| Specification | Details |
| --- | --- |
| **Plugin Name** | Royal Hotel Booking (`royal-hotel-booking`) |
| **Developer** | Royal Technologies ([royaltechbd.com](https://www.royaltechbd.com/)) |
| **Current Version** | `26.12.01` |
| **Requirements** | WordPress `6.2+` (Tested up to `6.7`), PHP `8.0+` |
| **Post Types & Taxonomies** | `rhb_room` (`rhb_room_category`, `rhb_room_amenity`), `rhb_booking` |
| **Frontend Delivery** | 5 Shortcodes + 5 Native Elementor Widgets |
| **Payment Gateways** | Pay at Hotel, bKash Manual, Nagad Manual, Stripe Checkout + Webhook |
| **Channel Sync** | Two-way RFC 5545 `.ics` iCal Export & Import (Booking.com, Airbnb, Google Calendar) |
| **Licensing & Updates** | RoyalAuth Ed25519 local-first verification + private auto-updater |

## **1. Atomic Availability & Physical Unit Management**

The biggest operational failure in lightweight booking plugins happens when two guests click “Confirm” within the same second—or when a reservation comes in through Booking.com while someone is checking out on your website.

Royal Hotel Booking addresses concurrency at the database layer. During checkout, `BookingService` acquires a MySQL advisory lock (`GET_LOCK`) per room before querying normalized inventory tables (`room_units`, `allocations`, `bookings`, and `blocks`). Two guests can never claim the same physical unit simultaneously.

Beyond abstract room-type inventory, front-desk staff can track individual physical rooms (such as `101`, `102`, or `201`) with floor assignments and live housekeeping statuses:

- **Clean** — Ready for immediate guest check-in
- **Dirty** — Flagged for housekeeping turnaround
- **Inspected** — Verified by floor supervisor
- **Maintenance** — Temporarily held out of service

An interactive **Availability & Rate Calendar** (tape chart) displays every unit across dates alongside daily seasonal rates, allowing reception teams to click open date cells to block maintenance dates or manually assign room units. You can also switch between **Instant Booking (Auto Confirm)**, **Manual Booking (Requires Admin Approval)**, or **Showcase Catalog Mode** when you want to present rooms without online checkout.

## **2. Dynamic Revenue Engine: Variable Plans, Seasons & Stay Rules**

Hotel pricing is rarely static. A single Deluxe Suite often needs different rates for Friday–Saturday weekends, holiday peak seasons, extra guests, and extended stays. Royal Hotel Booking calculates quotes transparently line by line:

- **Standard & Variable Rooms:** Offer a single nightly rate or configure multiple rate plans per room—such as *Room Only*, *Bed & Breakfast*, or *Non-Refundable*—with independent refundable flags and deposit rules.
- **Seasonal Overrides & Priorities:** Create named date-range seasons with priority ranking and apply fixed amounts, percentage markups/discounts, or flat overrides on nightly, weekend, and extra-guest rates.
- **Configurable Weekend Days:** Choose which weekdays trigger weekend pricing (defaulting cleanly to Friday and Saturday, or easily adjusted to Saturday–Sunday for Western properties).
- **Per-Guest Surcharges:** Define included adults and children per rate plan, plus automatic nightly surcharges for extra adults or extra children up to room capacity limits.
- **Stay Rules & Length-of-Stay (LOS) Discounts:** Enforce minimum and maximum nights, restrict allowed check-in or check-out weekdays, set advance booking windows, and reward multi-night guests with automatic percentage discounts.
- **Extras, Coupons, Taxes & Deposits:** Attach optional or required extras priced `per_booking`, `per_night`, `per_person`, or `per_person_night`; apply percentage or fixed coupon codes; configure VAT/service charges; and collect partial deposits (percentage, fixed amount, or first-night rate) at checkout.

## **3. Global & Local Payment Flows: Stripe, bKash, Nagad & Pay at Hotel**

Converting international travelers and domestic guests requires meeting both audiences with familiar checkout options:

1. **Stripe Checkout & Signed Webhooks:** Redirect guests to Stripe-hosted checkout in Test or Live mode for full balances or partial deposits, backed by a dedicated REST webhook endpoint (`/wp-json/rhb/v1/stripe-webhook`) that reconciles payments automatically.
2. **bKash & Nagad Manual Verification:** Ideal for resorts and hotels across Bangladesh. Guests view your Merchant, Personal, or Agent account details, transfer the booking total or deposit, and enter their sender phone number plus `TrxID`. The booking enters `on_hold` while pending payments appear on the dashboard for one-click **Approve** or **Reject** verification.
3. **Pay at Hotel:** Let trusted guests reserve online (instant or approval-based) and settle the balance at reception upon arrival.

## **4. Two-Way iCal Channel Sync for Booking.com, Airbnb & Google Calendar**

Running direct bookings alongside OTAs should never mean manually copying reservations every evening. Under **Royal Hotel → iCal Sync**, each room (and optional unit) exposes a token-protected RFC 5545 `.ics` export URL that you paste straight into Booking.com, Airbnb, or Google Calendar.

Conversely, you can import external `.ics` feeds from each OTA and trigger manual or hourly background syncs. Imported reservations write directly into the `blocks` table, automatically removing those dates from website availability without interfering with your internal guest ledger.

## **5. Front-Desk Command Center, Reports & Automated Alerts**

Once live, reception teams and managers get a dedicated operational workspace instead of raw post lists:

- **Arrivals, Departures & In-House KPIs:** The main Dashboard highlights today’s check-ins, check-outs, live unit occupancy percentage, monthly revenue, pending bKash/Nagad verifications, and rooms pending cleaning.
- **Occupancy, ADR & RevPAR Analytics:** The **Reports** view computes Occupancy Rate, Average Daily Rate (ADR), and Revenue Per Available Room (RevPAR) for any custom date range, broken down by room type and payment gateway—plus one-click CSV export.
- **HTML Email & WhatsApp Automation:** Trigger branded HTML confirmation emails and automated WhatsApp alerts via **Meta WhatsApp Cloud API** or a **custom JSON webhook**, plus quick click-to-chat actions and an optional Passport/NID field at checkout.
- **Printable Invoices & Self-Service Lookup:** Every reservation generates a clean, print-ready HTML/PDF invoice, and guests can check reservation status or print their receipt anytime via the booking lookup portal.

## **6. Five Elementor Widgets, Shortcodes & Agency White-Labeling**

Whether you build with Elementor or standard block and classic pages, Royal Hotel Booking fits directly into your site design. All frontend assets (including local SweetAlert2 and Select2 bundles—with zero external CDN dependencies) honor customizable CSS color tokens configured under **Settings → Colors & Branding**.

| Shortcode | Elementor Widget | Purpose |
| --- | --- | --- |
| `[rhb_search]` | **Hotel Availability Search** | Live check-in/out date, guest, and category search with instant matching results |
| `[rhb_rooms columns="3" category="" limit="6"]` | **Hotel Rooms Grid** | Responsive room showcase cards with rates, amenities, and booking links |
| `[rhb_booking_form room_id="0"]` | **Hotel Booking Form** | Complete reservation checkout with dynamic quotes, extras, coupons & payment gateways |
| `[rhb_room_calendar room_id="0"]` | **Room Availability Calendar** | Guest-facing monthly availability and nightly rate calendar |
| `[rhb_booking_lookup]` | **Guest Booking Lookup** | Self-service status lookup and printable invoice portal using booking code & email/phone |

For WordPress agencies building client hotel websites, the **Colors & Branding** tab also unlocks full **white-label control**: rename the plugin brand, customize the sidebar menu label and tagline, hide the developer **About** tab, and harmonize all admin and frontend colors with the hotel’s visual identity.

## **Who Benefits Most From Royal Hotel Booking?**

- **Boutique Resorts, Eco-Cottages & Hill/Beach Properties:** Eliminate manual WhatsApp spreadsheet chaos, enforce weekend and holiday peak pricing, and accept bKash/Nagad deposits cleanly.
- **City Hotels & Serviced Apartments:** Manage multi-unit room floors, housekeeping readiness, corporate VAT invoices, and Stripe card bookings in one dashboard.
- **Vacation Rental Hosts:** Keep Airbnb, Booking.com, and your direct website calendar synchronized via two-way `.ics` feeds.
- **WordPress Agencies & Freelancers:** Deliver commercial hospitality websites rapidly using 5 native Elementor widgets and full white-label branding.

## **Quick Launch Checklist**

1. **Install & Activate License:** Upload and activate **Royal Hotel Booking**, then verify your RoyalAuth license key under **Royal Hotel** to unlock all PMS modules.
2. **Configure General, Tax & Gateways:** Set property details, currency (BDT, USD, EUR, etc.), check-in/out times, VAT percentage, deposit rules, and activate Pay at Hotel, bKash, Nagad, or Stripe under **Settings**.
3. **Create Rooms, Physical Units & Seasons:** Add your rooms (`rhb_room`), assign unit numbers (e.g., `101`, `102`), define rate plans, and add seasonal or weekend pricing rules under **Rooms & Units** and **Pricing & Rules**.
4. **Connect iCal Feeds & Alerts:** Exchange `.ics` URLs with Booking.com or Airbnb under **iCal Sync**, and enable HTML email plus Meta WhatsApp Cloud API alerts.
5. **Publish Booking Pages:** Drop the 5 **Elementor** widgets (or shortcodes) onto your Homepage, Rooms Catalog, Booking Checkout, and Guest Lookup pages.

## **Frequently Asked Questions**

**1. Can Royal Hotel Booking prevent two guests from booking the same room at the same time?**  
Yes. Checkout acquires a MySQL advisory lock (`GET_LOCK`) per room before validating free physical units against active allocations, manual blocks, and imported iCal events, preventing race-condition double bookings.

**2. Does it support variable rate plans like Room Only vs. Bed & Breakfast?**  
Yes. Any room can be configured as a **Standard** single-rate room or a **Variable** room with multiple rate plans, each carrying its own base rate, weekend override, included guest count, extra-guest fee, refundable flag, and deposit rule.

**3. How do bKash and Nagad payments work?**  
Guests select bKash or Nagad at checkout, send the required total or deposit to your configured Merchant, Personal, or Agent number, and submit their sender phone and `TrxID`. Admins review pending submissions on the Dashboard and click **Approve** or **Reject**, which updates the booking status and triggers confirmations automatically.

**4. Can we display rooms without enabling online checkout yet?**  
Yes. Under **Settings → Booking & Rules**, switching Booking Mode to **Booking Disabled (Showcase Catalog Mode)** turns the site into a clean accommodation showcase while keeping room data intact.

**5. Is it compatible with Elementor and custom brand colors?**  
Yes. It registers five dedicated Elementor widgets under its own category and allows full admin and frontend color customization—plus white-label plugin renaming and hiding the developer About tab—directly inside Settings.

## **Ready to Own Your Hotel Reservations?**

Stop surrendering a quarter of every booking to third-party marketplaces or wrestling with disconnected form plugins. Explore our complete WordPress plugin catalog or request **Royal Hotel Booking** for your property or agency projects on [Royal Technologies](https://www.royaltechbd.com/plugins/).

[Order Royal Hotel Booking](https://www.royaltechbd.com/orderquery/?productservice=Royal%20Hotel%20Booking)
[Explore All Plugins](https://www.royaltechbd.com/plugins/)
