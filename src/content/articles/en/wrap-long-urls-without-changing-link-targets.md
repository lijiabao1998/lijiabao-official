---
title: "How should long web addresses wrap without changing the destination?"
description: "A link can fit a phone without changing its destination. Diagnose the text, the link target and the minimum width of the containing item, then test both navigation and copying."
date: 2026-12-06
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "MDN Web Docs: overflow-wrap"
    url: "https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-wrap"
  - title: "W3C: reflowing long URLs"
    url: "https://www.w3.org/WAI/WCAG22/working-examples/css-reflow-url/"
---

A link that pushes a paragraph beyond the viewport is a layout problem before it is a URL problem. Start by asking why readers need to see long URLs in full. A reference to a guide can use the guide's title. A tutorial that teaches someone to read a path may need every character on screen.

![A long paper strip passes through a narrow reading frame.](../../../assets/articles/wrap-long-urls-without-changing-link-targets/en-hero.webp)

## When do readers need long URLs on screen?

A descriptive link such as “Read the installation guide” usually communicates more than a raw address. The reverse is true when two examples differ by a path segment or by the case of one letter. In that setting, hiding the difference behind an ellipsis defeats the point of the example.

## Keep the destination separate from the label

The anchor's href tells the browser where to navigate. Its text tells readers what they can see and select. You may shorten a descriptive label while leaving the target intact. If you literally append three dots to a displayed address, however, selecting and copying that text will copy the dots too.

## Let the line break without editing the string

CSS overflow-wrap: anywhere allows a break in an otherwise unbreakable sequence when necessary. The browser can lay the remainder on another line without inserting a hyphen or a space into the underlying address. Ordinary words can still break at their normal boundaries when space permits.

## Use a deliberate break opportunity when it helps

The HTML wbr element supplies a place where the browser may wrap a line. This can make a structured identifier easier to scan. If one segment between hints remains wider than the screen, those hints alone will not solve the layout. Avoid storing invisible characters inside an address someone will copy.

## Why can the containing column still overflow?

In a flex or grid layout the immediate problem may be the minimum size of a child item. Inspect the overflowing box before changing the link. Where the child is supposed to shrink, min-width: 0 on that item can help. Clipping the ancestor can conceal the overflow without making the text readable, and may clip a focus indicator as well.

## How do you test long URLs at a narrow width?

Try a real address in a layout about 320 CSS pixels wide, then increase browser zoom and navigate with a keyboard. Look for horizontal scrolling in ordinary prose, verify a visible focus indicator and press Enter to confirm the destination. Include a short address as a control so a global word-breaking rule does not slip through unnoticed.

## Compare two different clipboard actions

Select the visible characters and paste them into a plain text field. Repeat with the browser's copy-link command. For long URLs used as examples, compare each result with its intended value. A descriptive label and its target can differ by design, but a copy-address button should return the address it promises.

A good fix leaves three things intact: the destination, the text the reader needs, and a usable narrow layout. Keeping long URLs readable should not require readers to reconstruct missing characters or drag the entire page sideways.

Related reading: [Image alt text and visible captions are different CMS outputs](https://lijiabao.dev/en/articles/image-alt-text-visible-caption-field-mapping/) · [Robots.txt does not lock an admin page: verify access control separately](https://lijiabao.dev/en/articles/robots-txt-not-admin-access-control/)
