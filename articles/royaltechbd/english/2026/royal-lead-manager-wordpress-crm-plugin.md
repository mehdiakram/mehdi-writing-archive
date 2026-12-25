---
archive_id: royaltechbd-5372
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5372
title: 'Royal Lead Manager: Free WordPress CRM and Lead Management Plugin'
slug: royal-lead-manager-wordpress-crm-plugin
language: en
status: publish
published_at: '2026-12-24T15:26:00'
published_at_gmt: '2026-12-24T09:26:00'
modified_at: '2026-12-24T15:18:47'
modified_at_gmt: '2026-12-24T09:18:47'
original_url: https://www.royaltechbd.com/royal-lead-manager-wordpress-crm-plugin/
author: S M Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- Bulk Email
- Bulk SMS
- Free WordPress Plugin
- Google Sheets Import
- Lead Management
- REST API
- Royal Lead Manager
- Royal Technologies
- WhatsApp Batch
- wordpress crm
content_hash: 8bc373cb88bb2faa3128c500f4dd17696a128c34b5ea6448aa551b897af715a5
archived_at: '2026-12-25T04:53:02.974621+00:00'
---

Royal Lead Manager is a free WordPress CRM plugin for small businesses in Bangladesh that work from a lead list. Schools, clinics, shops, agencies and service providers can keep every lead in WordPress, send a daily batch of WhatsApp messages by hand, and see who replied, who booked a demo and who needs a follow-up today.

![Royal Lead Manager free WordPress CRM plugin for leads, daily WhatsApp batches, follow-ups and reports](https://www.royaltechbd.com/wp-content/uploads/2026/12/royal-lead-manager-wordpress-crm-plugin.jpg)

The plugin is 100% free and open source under the GPL. There is no license key and no paid add-on. You can download it from the [Royal Lead Manager plugin page](https://www.royaltechbd.com/plugins/royal-lead-manager/) or directly from [GitHub](https://github.com/Royal-Technologies/Royal-Lead-Manager), and updates arrive in the WordPress Plugins screen from GitHub Releases.

## Leads built for Bangladeshi phone numbers

Most lead lists in Bangladesh live in Excel, a notebook or a phone contact list, and the same number gets saved three ways: 01711-000000, +8801711000000 and with Bangla digits. Royal Lead Manager normalizes every number to the 01XXXXXXXXX format, converts Bangla digits, strips spaces, dashes and country codes, and blocks duplicates both when you type a lead and at the database level.

Each lead has a type (school, clinic, shop or your own types), a status, an area, the product they are interested in, and a full activity timeline. The status pipeline runs from new, batch given, contacted and replied to demo booked, proposal sent and client, with excluded and opted out for people you should not contact again. You can add your own statuses and lead types in Settings.

## Daily WhatsApp batch, sent by you

The daily batch picks the next set of new leads, 20 by default, and shows them as ready cards with a prepared message. Templates rotate from card to card, so consecutive leads do not receive identical text, and placeholders such as name, type, area and product fill in automatically.

Every Open WhatsApp button is a standard wa.me click-to-chat link. The plugin never sends WhatsApp messages automatically, uses no unofficial API and does no scraping. You read the message and press Send yourself. That manual step is what keeps your number safe from suspension.

After sending, one click marks the lead as contacted and sets a follow-up two days later. Separate buttons record that a number has no WhatsApp, or that the person replied. Batch leads move out of the new list at once, so nobody appears in two batches.

## Import from CSV and Google Sheets

If your leads are already in Excel, export the sheet to CSV and import it with a column mapping screen. The importer shows which column goes where, lets you skip duplicates or update existing leads, and reports how many rows were added, updated, skipped or failed, with the reason for each failed row.

A published Google Sheets CSV link works the same way, and a normal Sheets link is converted automatically. Export goes the other direction: all leads or a filtered set, with a UTF-8 marker so Bangla names open correctly in Excel.

## Bulk email and bulk SMS, off until you turn them on

Bulk email and bulk SMS are built in, but both are off by default. Turn them on in Settings only for contacts who agreed to receive messages.

Email campaigns can be segmented by lead type, product, status and area. Messages go out slowly through a queue with an hourly limit, every email carries an unsubscribe link, and leads that fail three times are excluded automatically. Use a dedicated subdomain with SPF, DKIM and DMARC for bulk mail, not your main domain.

For SMS, connect your own gateway account. Presets are included for Alpha SMS, MimSMS, BDWebs, GreenWeb and SMSQ, plus a generic HTTP option for other providers. The editor counts Bangla Unicode parts as you type, estimates the total parts and cost, and can check your gateway balance. Follow BTRC rules and your approved sender ID, and never send to unknown or purchased lists.

## Dashboard, follow-ups and reports

The dashboard shows total leads, new, contacted, replied, demos booked, clients won, follow-ups due today with an overdue count, and how many numbers have WhatsApp. A 30-day activity chart and breakdowns by status, product and type show whether outreach is moving.

The follow-ups screen puts overdue and due-today leads first, with one-click WhatsApp, call and email actions, plus Done and Reschedule. Five starter Bangla templates, three for WhatsApp, one for email and one for SMS, are included so the first batch can go out the same day.

## REST API for other tools

A REST API under rlm/v1 lets other tools work with the same lead list. With an API key from Settings, you can list and filter leads, create and update them, add activity notes, pull the next daily batch with ready messages and WhatsApp links, and read dashboard statistics. That makes it possible to connect a form, a spreadsheet workflow or an assistant to the same data without copying numbers around.

## How to install

1. Download [royal-lead-manager.zip](https://github.com/Royal-Technologies/Royal-Lead-Manager/releases/latest/download/royal-lead-manager.zip) from GitHub Releases.
2. In WordPress Admin, go to Plugins, then Add New, then Upload Plugin.
3. Upload the ZIP, click Install Now, then Activate.
4. Open Lead Manager in the admin sidebar and import your first list.

You need WordPress 6.0 or later, PHP 7.4 or later, and MySQL 5.7 or MariaDB 10.3 or later. Deactivating the plugin keeps all data. Uninstall removes tables only if you switch that option on in Settings first.

Royal Lead Manager is one of the free plugins from Royal Technologies. You can see the rest, including [Royal Woo2PDF](https://www.royaltechbd.com/royal-woo2pdf-woocommerce-pdf-catalog-plugin/) for WooCommerce PDF catalogs, on the [WordPress Plugins page](https://www.royaltechbd.com/plugins/). For setup help, message Royal Technologies on WhatsApp at 01552333272.
