---
title: "How many times must you press Tab to reach the article?"
description: "Test a keyboard shortcut past repeated navigation by following the focus before and after activation, including on an article with no interactive content."
date: 2026-12-03
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "W3C technique G1 for bypassing repeated content"
    url: "https://www.w3.org/WAI/WCAG22/Techniques/general/G1"
---

A skip link near the beginning of an article page can save a keyboard reader a dozen stops at every visit. Put it before the repeated navigation and point it at the main content. Then check where the next press of Tab goes. A viewport that scrolls to the title tells only part of the story.

![A keyboard beside a monitor at the start of an article.](../../../assets/articles/skip-to-main-content-keyboard-focus/en-hero.webp)

## Where should the first skip link appear?

Load an article in a fresh tab and enter the document from the address bar. On a simple article layout, the shortcut will usually be the first control you reach. The point of this position is practical. A reader who already knows the menu can choose the article before working through all the links in the menu. W3C technique G1 illustrates this pattern.

## Give the destination an identity

A native anchor can target the main region by its unique identifier. For instance, a fragment of #main and a main element with the matching id provide a simple starting point. Do not reuse that id for a promotional panel above the article. A link can appear to work while taking readers to the wrong section.

## Read the label without a mouse

Some designs reveal the shortcut only while it has keyboard focus. In that case the focused label and focus outline must both fit on screen. Hiding the element with display:none removes it from the keyboard sequence. Pay attention to sticky headers and containers that clip their children at narrow widths.

## After activating the skip link, press Tab again

Choose an article with a link in its opening paragraphs. Press Enter on the shortcut, then press Tab. If you land on the second item of the main menu, the page may have scrolled without moving the starting point for keyboard navigation. Check the browser’s native fragment behavior and the focusability of the destination before adding custom scripting.

## What if the article has no interactive elements?

The next focusable control may be after the article. That can be a perfectly reasonable result. Use a screen reader to check whether the reading position has reached the main heading, then repeat the keyboard test using an article with a link in the body. Record what you observed in each case.

## Repeat the test after a client-side transition

Open a second article through the site navigation without refreshing the page. The application may have replaced the original main region. Test the skip link again on the new article and make sure the visible title is clear of the sticky header. A passing test on the first document does not exercise this transition.

The most informative acceptance note for a skip link names three things. Record what had focus before Enter, where reading resumed, and which control received the next Tab. A teammate can reproduce those observations without guessing what “works” meant.

Related reading: [Can a native FAQ disclosure work with a keyboard?](https://lijiabao.dev/en/articles/native-details-summary-keyboard-access/) · [Noopener, noreferrer and nofollow solve different link problems](https://lijiabao.dev/en/articles/external-link-noopener-noreferrer-nofollow/)
