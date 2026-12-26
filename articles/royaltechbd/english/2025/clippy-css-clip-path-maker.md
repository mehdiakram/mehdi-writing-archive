---
archive_id: royaltechbd-3793
source: royaltechbd
source_name: Royal Technologies
wordpress_id: 3793
title: Clippy – CSS clip-path Maker
slug: clippy-css-clip-path-maker
language: en
status: publish
published_at: '2025-05-05T20:13:39'
published_at_gmt: '2025-05-05T14:13:39'
modified_at: '2026-12-25T22:32:20'
modified_at_gmt: '2026-12-25T16:32:20'
original_url: https://www.royaltechbd.com/clippy-css-clip-path-maker/
author: S M Mehdi Akram
categories:
- Tools
tags:
- Clippy
- CSS clip-path
- CSS tool
- free tool
- polygon
- Royal Technologies
- Web Design
content_hash: 6c5887a7dd1d8ef6db07fe50d189ea02846aa8ad58ecfe95f4881625d223fc4d
archived_at: '2026-12-26T04:50:19.128459+00:00'
---

Images and boxes on a website do not always have to be rectangles. The CSS `clip-path` property clips an element into a circle, triangle, star, arrow or a polygon you draw yourself. Working out the numbers for such a shape by hand is slow and error prone. Clippy and the CSS clip-path Maker do that maths in the browser for you.

Both tools are free, run online and need no installation or account. You pick a shape, drag its points until it looks right, and copy the generated CSS into your stylesheet. They are listed together in the [Royal Technologies free tools](https://www.royaltechbd.com/free-tools/) directory.

## What clip-path does

The `clip-path` property decides which part of an element is visible and which part is hidden. As the tool pages explain, an element can be clipped to a basic shape such as circle, ellipse, polygon or inset, or to an SVG source. Apply it to a photo and the photo itself takes that shape while the rest disappears.

Common uses include angled banner edges, round profile photos, wave-cut card headers and arrow-shaped buttons. Designs like these once needed a photo editor and a transparent PNG. With clip-path the same image stays in place and only the CSS changes when you want a different shape.

## Clippy or CSS clip-path Maker

[Clippy](https://royal-technologies.github.io/clippy/) and the [CSS clip-path Maker](https://royal-technologies.github.io/css-clip-path-maker/) work in almost the same way. Both offer preset shapes, a Custom shape mode for placing your own points, and Demo Background photos so you can judge the result on a real image. Clippy ships with demo photos of the Bangladesh flag, a village, a bird nest and a sunset, while the other tool uses a different set of pictures.

The source code of both tools is public on GitHub. You can read or download it from the [Clippy repository](https://github.com/Royal-Technologies/clippy) and the [CSS clip-path Maker repository](https://github.com/Royal-Technologies/css-clip-path-maker), and host a copy on your own server if you prefer.

## How to use the tools

1. Open [Clippy](https://royal-technologies.github.io/clippy/) or the [CSS clip-path Maker](https://royal-technologies.github.io/css-clip-path-maker/).
2. Click one of the preset shapes, for example a triangle, rhombus or star.
3. Drag the points on the shape with the mouse until the outline matches your design.
4. For a shape of your own, switch to Custom shape and place the points yourself.
5. Change the Demo Background to check how the shape looks over different photos.
6. Copy the generated `clip-path` code shown below the preview.
7. Paste it into your CSS, for example `.banner img { clip-path: polygon(0 0, 100% 0, 100% 85%, 0 100%); }`
8. Reload your page and check the result. Drag the points again and copy fresh code if you need adjustments.

## Rounded inset shapes and animation

The inset shape optionally accepts values similar to `border-radius`, which gives rounded edges. The tool page itself warns that this newer feature may be buggy in some browsers, so test an inset design in a few browsers before using it on a live site.

Animation is also possible. When two clip-path shapes have the same number of points, CSS transitions and animations can morph one shape into the other, for example straightening a cut corner on hover. If the point counts differ, the shape will jump instead of moving smoothly.

## Limits to keep in mind

Clipping hides part of an element but does not shrink the space it occupies. Neighbouring text will not flow into the clipped area, so allow for that in your layout. Shadows and borders are clipped along with everything else, which can surprise designers who expect a border to follow the new outline.

For browser support, both tool pages point to Can I Use. Modern browsers generally handle clip-path well, but if some of your visitors use older browsers, write the CSS so the plain rectangular version still looks acceptable without the clip.

You will find more free utilities in the [free tools directory](https://www.royaltechbd.com/free-tools/). Start by dragging points on the demo page, and when the shape looks right, paste the code into your site.
