---
archive_id: royaltechbd-5382
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5382
title: 'Royal Post2Social: Free WordPress Plugin to Auto-Publish Posts to Social Media'
slug: royal-post2social-wordpress-social-auto-publish-plugin
language: en
status: publish
published_at: '2026-12-24T22:35:00'
published_at_gmt: '2026-12-24T16:35:00'
modified_at: '2026-12-24T22:24:49'
modified_at_gmt: '2026-12-24T16:24:49'
original_url: https://www.royaltechbd.com/royal-post2social-wordpress-social-auto-publish-plugin/
author: S M Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- Auto Publish
- Bluesky
- Buffer
- Discord
- Free WordPress Plugin
- Mastodon
- Royal Post2Social
- Royal Technologies
- Slack
- Social Scheduler
- Telegram
- WordPress Social Media Plugin
- Zernio
content_hash: 3845c0e0e08bab4abb8841ff7b667302444000263e9e0d2d9eef51a2b44d8767
archived_at: '2026-12-25T04:53:03.010681+00:00'
---

Royal Post2Social is a free WordPress plugin that sends your posts to social media from inside WordPress. Publish or update a post and it goes out under rules you set once, or write a standalone update in the Composer and schedule it on a visual monthly calendar. The free core is on [WordPress.org](https://wordpress.org/plugins/royal-post2social/) under the GPL, with no license key, no registration and no artificial limits on accounts, channel rules or log retention.

![Royal Post2Social free WordPress plugin to auto-publish posts to Buffer, Zernio, Telegram, Bluesky, Mastodon, Discord and Slack](https://www.royaltechbd.com/wp-content/uploads/2026/12/royal-post2social-wordpress-social-auto-publish-plugin.jpg)

Full details, the Free and Pro comparison and pricing are on the [Royal Post2Social plugin page](https://www.royaltechbd.com/royal-post2social/). This article explains how the free plugin works and where the optional Pro add-on fits.

## Two ways to connect: hubs and direct channels

The free core connects two scheduling hubs. Buffer works through its official GraphQL API and Zernio through its REST API v1, including presigned media upload. Through Buffer or Zernio you can publish or queue updates to the networks connected there, such as Facebook, Instagram, LinkedIn, Google Business Profile, Pinterest, X, Threads, TikTok and YouTube. Facebook and Instagram are not direct channels in the free core, so they need a Buffer or Zernio account.

Five channels connect directly from WordPress, with no hub in between: Telegram through the Bot API, Bluesky through the AT Protocol with rich link and hashtag facets, Mastodon on your own instance, Discord with rich embeds and Slack with Block Kit messages. You bring your own API keys, bot tokens, app passwords and webhook URLs.

## Auto-publish rules for every post type

Rules can trigger On Publish, On Update, or both, and they cover all public post types: posts, pages, WooCommerce products and custom post types. Each channel can carry unlimited status messages, so the same post does not have to read identically everywhere. Schedule modes include Share Immediately, Add to Queue, Top of Queue, Custom Delay, Relative to Custom Field Date and Draft, along with media modes for the featured image.

Status text is built from dynamic tags with autocomplete and a live preview. Core tags include {title}, {excerpt}, {url}, {short\_url}, {hashtags}, {categories}, {tags}, {author}, {date}, {language} and {language\_code}, with options such as excerpt word count and content character count. The language tags read Polylang and WPML, the interface is fully translatable through translate.wordpress.org, and the layout supports RTL languages.

## Composer, calendar and one-click retry

Not every social update starts as a blog post. The Composer creates standalone posts, schedules them per channel and tracks delivery status for each target. The visual monthly calendar shows everything that is queued, and a failed target can be retried in one click instead of rebuilding the post.

Inside the post editor, a metabox lets you switch auto-publishing off for that post, send it immediately, reset duplicate locks and inspect recent activity logs. For Google Business Profile, a sanitizer strips phone numbers and hashtags and enforces the character limit before sending.

## Security and privacy

Tokens and secrets are encrypted at rest with AES-256-CBC and redacted in logs. The plugin checks nonces and user capabilities on its actions, and it contacts an external service only after an administrator configures and enables that account or channel. Nothing is sent anywhere before you add credentials. Uninstalling keeps accounts, rules and logs by default, so a reinstall finds your setup intact; complete data removal on uninstall is an option in Settings.

## How to install

1. In WordPress Admin, go to Plugins, then Add New Plugin, and search for Royal Post2Social. You can also upload the plugin folder to /wp-content/plugins/.
2. Install and activate Royal Post2Social.
3. Open Royal Post2Social, then Accounts & Channels, and connect Buffer, Zernio, Telegram, Bluesky, Mastodon, Discord or Slack.
4. Set your message templates under Auto-Publish Rules, or publish straight away from the Composer.

Updates then arrive through the normal WordPress Plugins screen from WordPress.org. The current release at the time of writing is version 26.12.23.2.

## What Royal Post2Social Pro adds

Pro is an optional add-on that installs alongside the free plugin, keeping your accounts, rules and schedules. It costs $20 or 2,500 BDT for a lifetime license on one domain, payable by bKash, Nagad, bank transfer or international card.

Pro adds 1-click Cloud OAuth for Facebook, Instagram, LinkedIn, Google Business Profile, Pinterest, X, YouTube and Buffer, a Zoho Social API v2 hub, and nine more direct channels: Microsoft Teams, Reddit, Medium, Dev.to, Ghost, Tumblr, Pixelfed, Lemmy and Remote WordPress. It also adds conditional routing by author, taxonomy, language and custom fields, evergreen auto-repost with unsent catch-up, an AJAX bulk publisher by date range, advanced tags for ACF, Yoast SEO, Rank Math, AIOSEO, SEOPress, WooCommerce, events plugins and Bitly, multi-image posts up to 10 images, native video, WebP to JPG conversion, Bangla and English social card generation, role access control, CSV log export, WP-CLI commands and RoyalAuth auto-updates with priority support.

[Order Royal Post2Social Pro Lifetime License](https://www.royaltechbd.com/orderquery/?productservice=Royal%20Post2Social%20Pro%20-%20Lifetime%20License%20%28%2420%20%2F%20%E0%A7%B32%2C500%29) for $20 or 2,500 BDT, or [order on WhatsApp](https://wa.me/8801552333272?text=Hello%20Royal%20Technologies%2C%20I%20want%20to%20order%20Royal%20Post2Social%20Pro%20Lifetime%20License%20%28%2420%20%2F%20%E0%A7%B32%2C500%29.).

Royal Post2Social sits alongside our other free plugins, including [Royal Woo2PDF](https://www.royaltechbd.com/royal-woo2pdf-woocommerce-pdf-catalog-plugin/) for WooCommerce PDF catalogs and [Royal Lead Manager](https://www.royaltechbd.com/royal-lead-manager-wordpress-crm-plugin/), a WordPress CRM for Bangladeshi businesses. See the full list on the [WordPress Plugins page](https://www.royaltechbd.com/plugins/). For setup help, message Royal Technologies on WhatsApp at 01552333272.
