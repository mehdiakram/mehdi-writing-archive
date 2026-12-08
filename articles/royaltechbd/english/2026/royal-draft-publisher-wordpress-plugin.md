---
archive_id: royaltechbd-5071
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 5071
title: 'Royal Draft Publisher Released: Send WordPress Draft Posts Through an API'
slug: royal-draft-publisher-wordpress-plugin
language: en
status: publish
published_at: '2026-12-07T23:37:29'
published_at_gmt: '2026-12-07T17:37:29'
modified_at: '2026-12-08T12:35:37'
modified_at_gmt: '2026-12-08T06:35:37'
original_url: https://www.royaltechbd.com/royal-draft-publisher-wordpress-plugin/
author: S M Mehdi Akram
categories:
- Our Plugins
- Wordpress
tags:
- API key
- draft post
- github
- Rank Math
- REST API
- Royal Draft Publisher
- Royal Technologies
- WordPress Automation
- WordPress Plugin
- Yoast SEO
content_hash: aa8a0eda881a1f5828e9261a6379ae883b8ac14f08e26b5caf1d28c00cfcba33
archived_at: '2026-12-08T10:01:28.106011+00:00'
---

**Royal Draft Publisher**, a new free WordPress plugin from Royal Technologies, is now available. It lets an external tool, script, or AI assistant send draft posts to your WordPress site through the REST API, without a browser login.

The rule is simple: the API can only create drafts. There is no publish endpoint and no delete endpoint, and published posts cannot be changed. Every post waits for a person to review and publish it.

![Royal Draft Publisher - send WordPress draft posts through an API without a browser login.](https://www.royaltechbd.com/wp-content/uploads/2026/12/royal-draft-publisher-1-1024x538.jpg)

## What It Can Do

List categories, check whether a slug is already used, upload images, and create or update drafts with title, content, slug, categories, tags, and excerpt. With Rank Math or Yoast SEO active, the SEO title, meta description, and focus keyword are written with the draft.

The featured image filename must exactly match the post slug. If an image with that name already exists, the plugin reports a conflict instead of renaming the upload silently. Repeating the same request never creates a duplicate draft.

## Security

The API key is shown once; only its SHA-256 hash is stored. HTTPS is required and the key travels in a header, never in the URL. Failed attempts are rate limited, overall use is capped at 120 requests per hour, and drafts are created as one fixed author user. Deleting or rotating the key stops the old one immediately.

## Installation

1. Download royal-draft-publisher.zip from GitHub Releases.
2. Upload it in Plugins > Add New > Upload Plugin and activate it.
3. Select a dedicated Editor as the draft author in Settings > Royal Draft Publisher.
4. Generate the API key, copy it from the popup, and paste it into your tool’s secure connect page.

Requirements: WordPress 6.0 or later, PHP 7.4 or later, and HTTPS. Updates arrive through GitHub Releases on the native WordPress Plugins screen.

[View the Plugin Page](https://www.royaltechbd.com/plugins/royal-draft-publisher/)

[Download from GitHub](https://github.com/Royal-Technologies/royal-draft-publisher/releases)
