---
archive_id: shamokaldarpon-7113
source: shamokaldarpon
source_name: সমকাল দর্পণ
wordpress_id: 7113
title: 'Royal Draft Publisher: API দিয়ে WordPress-এ Draft পোস্ট পাঠানোর প্লাগইন'
slug: royal-draft-publisher-wordpress-plugin
language: bn
status: publish
published_at: '2026-12-07T23:19:28'
published_at_gmt: '2026-12-07T17:19:28'
modified_at: '2026-12-07T23:19:47'
modified_at_gmt: '2026-12-07T17:19:47'
original_url: https://www.shamokaldarpon.com/7113/royal-draft-publisher-wordpress-plugin
author: এস এম মেহেদী আকরাম
categories:
- টিপস এন্ড ট্রিকস
- ওয়ার্ডপ্রেস
tags:
- API key
- draft post
- GitHub
- Rank Math
- REST API
- Royal Draft Publisher
- Royal Technologies
- WordPress automation
- WordPress Plugin
- Yoast SEO
content_hash: f7a386ca1938e6593552d70ba8792ec3b02bc4367af25c7bf88f20eae0a7f745
archived_at: '2026-12-08T10:03:04.347444+00:00'
---

Royal Draft Publisher একটি ফ্রি WordPress প্লাগইন, যার কাজ ব্রাউজারে লগইন না করেই বাইরের কোনো টুল থেকে সাইটে Draft পোস্ট পাঠানো। প্লাগইনটি Royal Technologies তৈরি করেছে। এর সবচেয়ে বড় সীমাবদ্ধতাই এর নিরাপত্তা: API দিয়ে পোস্ট Publish করা যায় না, Delete-ও করা যায় না। পোস্ট সবসময় Draft অবস্থায় তৈরি হয়, তারপর সাইটের দায়িত্বপ্রাপ্ত ব্যক্তি যাচাই করে নিজে Publish করেন।

যাঁরা নিয়মিত অনেক পোস্ট লেখেন বা AI টুল, স্ক্রিপ্ট কিংবা অন্য সফটওয়্যার থেকে WordPress-এ লেখা পাঠান, তাঁদের জন্য প্রতিবার ব্রাউজারে লগইন করে কপি-পেস্ট করা সময়সাপেক্ষ। আবার পুরো অ্যাডমিন পাসওয়ার্ড কোনো টুলকে দিয়ে দেওয়াও ঝুঁকির। এই প্লাগইন মাঝামাঝি একটি পথ দেয়: একটি সীমিত ক্ষমতার API key, যা দিয়ে শুধু Draft তৈরি, Draft হালনাগাদ আর ছবি আপলোড করা যায়।

![ব্রাউজার ছাড়াই ড্রাফট পোস্ট পাঠান — Royal Draft Publisher প্লাগইন](https://www.shamokaldarpon.com/wp-content/uploads/2026/12/royal-draft-publisher-wordpress-plugin.jpg)

## কী কী করা যায়

API দিয়ে সাইটের category তালিকা দেখা যায়, কোনো slug আগে থেকে ব্যবহৃত হচ্ছে কিনা যাচাই করা যায়, ছবি আপলোড করা যায় এবং শিরোনাম, লেখা, slug, category, tag ও excerptসহ Draft পোস্ট তৈরি করা যায়। তৈরি করা Draft পরে API দিয়েই হালনাগাদ করা যায়, তবে প্রকাশিত পোস্টে API দিয়ে কোনো পরিবর্তন করা যায় না।

সাইটে Rank Math বা Yoast SEO থাকলে SEO title, meta description ও focus keyword-ও Draft-এর সঙ্গে বসানো যায়। দুটির একটিও না থাকলে প্লাগইন সতর্কবার্তা ফেরত দেয়, সংরক্ষণ হয়েছে বলে ভান করে না।

ফিচার ইমেজের ক্ষেত্রে একটি নিয়ম কঠোরভাবে মানা হয়: ছবির ফাইলের নাম হতে হবে পোস্টের slug-এর হুবহু সমান। একই নামের ছবি আগে থেকে থাকলে প্লাগইন নিজে থেকে নাম বদলে আপলোড করে না, বরং conflict জানিয়ে দেয়। ছবি হিসেবে শুধু JPG, PNG ও WebP ফাইল নেওয়া হয় এবং আকারের সীমা সেটিংস থেকে ঠিক করা যায়।

নেটওয়ার্কের কারণে একই অনুরোধ দুইবার পাঠানো হলেও duplicate Draft তৈরি হয় না। প্রতিটি অনুরোধের সঙ্গে একটি client request ID থাকে, প্লাগইন সেটি মিলিয়ে আগের Draft-টাই ফেরত দেয়।

## নিরাপত্তা ব্যবস্থা

API key তৈরি করার সময় একবারই দেখানো হয়। সাইটে key-টি সরাসরি সংরক্ষণ করা হয় না, রাখা হয় তার SHA-256 hash। সংযোগ অবশ্যই HTTPS হতে হবে এবং key পাঠাতে হয় header-এ, URL-এ কখনোই নয়।

ভুল key দিয়ে বারবার চেষ্টা করলে rate limit কাজ করে, আর সব মিলিয়ে ঘণ্টায় সর্বোচ্চ ১২০টি অনুরোধ নেওয়া হয়। Draft কোন ব্যবহারকারীর নামে তৈরি হবে, তা সেটিংসে আগেই ঠিক করে দেওয়া থাকে। এর জন্য আলাদা একটি Editor ব্যবহারকারী রাখা ভালো, মূল Administrator অ্যাকাউন্ট নয়।

সাম্প্রতিক অনুরোধের একটি log-ও থাকে, যেখানে সময়, কাজের ধরন, ফলাফল ও পোস্টের ID দেখা যায়। log-এ key বা পোস্টের লেখা থাকে না। key কখনো ফাঁস হয়ে গেলে সেটিংস থেকে মুছে ফেলা বা নতুন key তৈরি করলেই পুরোনোটি সঙ্গে সঙ্গে অকার্যকর হয়ে যায়। ফাঁস হওয়া key দিয়েও সর্বোচ্চ Draft তৈরি আর ছবি আপলোডই করা যেত, সাইটের সেটিংস বদলানো বা পোস্ট প্রকাশ করা যেত না।

## ইনস্টল ও সেটআপ

প্লাগইনটি চালাতে WordPress 6.0 বা তার পরের সংস্করণ, PHP 7.4 বা তার পরের সংস্করণ এবং সাইটে HTTPS লাগবে।

1. GitHub Releases থেকে royal-draft-publisher.zip ফাইলটি নামিয়ে নিন: <https://github.com/Royal-Technologies/royal-draft-publisher/releases>
2. WordPress অ্যাডমিনে Plugins > Add New > Upload Plugin-এ গিয়ে ZIP ফাইলটি আপলোড করে Activate করুন।
3. Draft-এর author হিসেবে আলাদা একটি Editor ব্যবহারকারী তৈরি করুন।
4. Settings > Royal Draft Publisher-এ গিয়ে ওই Editor-কে Draft author হিসেবে বেছে নিয়ে সংরক্ষণ করুন।
5. Generate API key বাটনে ক্লিক করে popup থেকে key-টি সঙ্গে সঙ্গে copy করুন। key আর দ্বিতীয়বার দেখানো হবে না।
6. key-টি আপনার টুলের secure connect পেজে বসান। চ্যাট বা ইমেইলে key পাঠাবেন না।

প্লাগইনে GitHub Releases থেকে auto-update-এর ব্যবস্থা আছে। নতুন সংস্করণ এলে WordPress-এর Plugins পেজেই update-এর বার্তা দেখা যাবে এবং সেখান থেকেই হালনাগাদ করা যাবে।

## সীমাবদ্ধতা

এই প্লাগইন দিয়ে পোস্ট Publish, Delete বা schedule করা যায় না। প্রকাশিত পোস্ট সম্পাদনা, মেনু, থিম, প্লাগইন বা সাইটের অন্য সেটিংসে হাত দেওয়ারও কোনো সুযোগ নেই। category আগে থেকে সাইটে থাকতে হবে, API দিয়ে নতুন category তৈরি হয় না, তবে নতুন tag তৈরি করা যায়।

সাইটের security প্লাগইন বা Cloudflare যদি REST API পুরোপুরি বন্ধ করে রাখে, তাহলে এই প্লাগইন কাজ করবে না। সেক্ষেত্রে wp-json পথটি খোলা আছে কিনা আগে যাচাই করে নিতে হবে।

যাঁদের কাজের ধরন এমন যে লেখা বাইরে তৈরি হয় আর প্রকাশের সিদ্ধান্ত মানুষের হাতেই থাকে, তাঁদের জন্য Royal Draft Publisher সেই কাজটুকুই করে, তার বেশি কিছু নয়। প্লাগইনটি GPL লাইসেন্সে প্রকাশিত এবং GitHub-এ এর সোর্স কোড দেখা যায়: <https://github.com/Royal-Technologies/royal-draft-publisher>

[Royal Draft Publisher প্লাগইনটি দেখুন](https://www.royaltechbd.com/plugins/royal-draft-publisher/)

[GitHub থেকে ডাউনলোড করুন](https://github.com/Royal-Technologies/royal-draft-publisher/releases)
