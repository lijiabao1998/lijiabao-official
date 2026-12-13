---
title: "Why Does a Colon Move When an Arabic Name Appears in an English List?"
description: "A score can appear on the wrong side of a name even when the underlying string is correct. Give the name its own direction boundary and keep the punctuation in the surrounding sentence."
date: 2026-12-13
tags: ["Web development", "HTML", "Bidirectional text"]
draft: false
sources:
  - title: "W3C, Inline markup and bidirectional text"
    url: "https://www.w3.org/International/articles/inline-bidi-markup/"
  - title: "MDN, the bdi element"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/bdi"
---

Wrap the name in a bdi element and leave the colon and score outside it. The name can then follow its own writing direction while the score stays with the English interface. This small boundary is often all you need to fix a surprising punctuation problem in bidirectional text.

![A smartphone and a keyboard on an indigo desk mat.](../../../assets/articles/isolate-bidi-names-in-a-list/en-hero.webp)

## Start with two rows

In a left-to-right document, type the word User followed by a space, Alice, a colon, a space and 12. Duplicate the row and replace Alice with ليلى. Keep both rows as ordinary inline text for now. Look at the position of the score relative to the entire name. It can appear on the left of the Arabic name even though the application appended the score last.

## Read the string before changing it

The browser stores characters in logical order. It uses the Unicode bidirectional algorithm to decide where to paint them. Letters have different directional properties, and punctuation takes clues from nearby characters. A colon between a name and a number carries no information about which part of your application supplied it. Reversing a stored display name would change the actual data and leave the next consumer with a new problem.

## Build a boundary around the value

Create a bdi element with document.createElement and assign the incoming name to its textContent. Append the English label, the new element and the score suffix to the parent in that order. The suffix starts with the colon. Passing the name as text also keeps a literal angle bracket in a name from being interpreted as markup. Inspect the result in the Elements panel and check that the suffix is a sibling of the isolated element.

## Who owns the colon?

Imagine removing scores from the product tomorrow. The colon would disappear along with the number, so it belongs to the surrounding interface. A pair of parentheses that a person deliberately included in their nickname would survive that change. Those characters belong inside the isolated value. This ownership test also works for separators in an activity feed or a list of contributors.

## Choose the right scope for automatic direction

An unadorned bdi element determines its own direction automatically. An existing span around the name can also use dir set to auto. Putting that setting on the entire row lets the first strong letter of User decide the direction before the browser reaches the name. A language tag helps identify a language for readers and software, but it does not supply the isolation boundary.

## Include one awkward name in the test

Try a name that starts with digits before its first Arabic letter. Then try a numeric account code and a blank name. A code made entirely of digits has no strong letter to signal the intended direction. If the product specifies a left-to-right code, give that field an explicit direction. Keep that decision separate from how the application treats personal names.

## Check what leaves the page

Copy the row into a plain text editor. The HTML boundary may disappear and the editor may arrange the same characters differently. Test plain text export as a separate feature. For the web view, switch the interface direction and make sure the surrounding label and score still read naturally. Finally compare the name element’s textContent with the original value. A visual correction should leave a person’s name intact.



Related reading: [Image dimensions and aspect ratio: reserving space before pictures load](https://lijiabao.dev/en/articles/image-dimensions-aspect-ratio-layout-shift/) · [Why a blocked crawler may never see your noindex directive](https://lijiabao.dev/en/articles/robots-disallow-noindex-crawl-access/)
