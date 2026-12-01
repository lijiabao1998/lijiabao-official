---
title: "Keeping long identifiers copyable on a narrow screen"
description: "Keep an identifier intact while letting narrow cards wrap it. Choose between HTML wbr and CSS overflow-wrap, then test what users actually copy."
date: 2026-12-01
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "MDN HTML wbr reference"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/wbr"
  - title: "MDN overflow-wrap reference"
    url: "https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-wrap"
---

A support representative reads an order number on a phone, copies it, and pastes it into a lookup form. The card needs a line break opportunity at a useful boundary. The lookup system needs the exact original text. Those two requirements can coexist without storing extra spaces in the identifier.

![A designer studies a phone and a wider tablet side by side.](../../../assets/articles/wbr-overflow-wrap-long-identifiers/en-hero.webp)

## What does a line break opportunity tell the browser?

The HTML wbr element marks a place where the browser may wrap if space runs out. A wide card can still display the entire identifier on one line. A br element does something different: it starts a new line even when the existing line has room.

## Give meaningful segments a place to part

Take TW2026ORDER000471. If the application knows the three segments, render TW2026, ORDER and 000471 as text nodes with a wbr between neighbouring segments. Keep a single original value for comparisons and for a copy button. The display markup does not need to become part of the stored value.

## What if a token has no convenient boundary?

The CSS declaration overflow-wrap: anywhere lets the browser find a line break opportunity inside an otherwise unbreakable string when necessary. Apply it to the text container. That also handles the case where one of the handpicked segments is itself wider than the available space.

## A line break opportunity cannot fix every container

Check whether the element inherits white-space: nowrap. In a flex layout, inspect the item that contains the label as well: a minimum width can keep the card wide even when its text could wrap. Try min-width: 0 on the item meant to shrink and test a narrow viewport again.

## An invisible character can still be data

A zero-width space is a character. It can travel into a clipboard value or an equality comparison. If the format belongs to the view, generate it when rendering and keep the canonical value intact. CSS and empty HTML elements do not add characters to the source identifier.

## Test the clipboard separately from the layout

Compare the pasted text with the original at both a wide and a narrow width. Test selecting the visible text and activating the copy button because these paths may use different code. Include an unusually long segment, keyboard activation and a viewport narrow enough to make wrapping visible.

A well-placed line break opportunity makes an identifier easier to read. A successful equality check after pasting establishes something separate and equally important: the reader can still use it.

Related reading: [Should a hero image use lazy loading? Start with LCP image discovery](https://lijiabao.dev/en/articles/lcp-hero-image-lazy-loading-discovery/) · [An API opens in the browser. Why does fetch still fail with CORS?](https://lijiabao.dev/en/articles/cors-browser-navigation-versus-script-access/)
