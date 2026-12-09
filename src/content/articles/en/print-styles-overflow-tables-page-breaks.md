---
title: "Why does a wide table get cut off in print preview?"
description: "A horizontally scrollable table can lose its final columns on paper. Test the scroll container, column widths and page breaks separately, then verify the exported PDF."
date: 2026-12-09
tags: ["Web development", "CSS", "Printing"]
draft: false
sources:
  - title: "MDN guide to printing"
    url: "https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing"
  - title: "MDN guide to CSS fragmentation"
    url: "https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fragmentation"
---

A table works on a phone because a reader can swipe to the right. A sheet of paper offers no such gesture. Before shrinking the entire document, use the print styles to find out whether the wrapper clips the table, the columns exceed the printable width, or the final rows never make it onto another page.

![A printed table lies next to its on-screen version on a desk.](../../../assets/articles/print-styles-overflow-tables-page-breaks/en-hero.webp)

## Give the test table three unmistakable landmarks

Use harmless sample data. Put a short marker in the first and last columns and a different one in the final row. Open print preview and record which ones appear. Missing rightmost cells suggest a width problem. A missing last row points you toward height, clipping or fragmentation. These failures look similar in a thumbnail.

## Check the wrapper in your print styles

A screen layout often uses overflow-x: auto around the table. Inspect the wrapper and its ancestors under print media. A fixed height, a maximum width or clipped overflow can preserve a little viewport on the page. Test relaxing those rules on this wrapper alone. Making overflow visible reveals the content. It does not make an oversized table fit the paper.

## Find the cell that refuses to shrink

A long part number, a no-wrap label or a fixed-width column can set a lower bound for the entire table. Let descriptive text wrap where that preserves its meaning. If the cell contains an identifier, verify that selecting and copying it still gives the original string. Removing the final column solves the visual symptom by losing data.

## Let a long table cross a page boundary

Keep genuine column headings in thead so a print engine that supports repeated headers has the information it needs. Try break-inside: avoid on a short row whose cells belong together. Applying that preference to an entire long table can waste space, and no rule can fit a row taller than the page into a smaller box.

## Why test print styles in a real print preview?

Emulating print media helps you see which rules apply. It does not give you every detail of pagination at a particular paper size and margin. Keep paper, orientation and scale constant, then export a PDF before and after your change. If your print styles work only in landscape, make that dependency clear to the person who will print the report.

## When a summary is a better deliverable

Ask what the reader needs to look up on paper. A labelled summary with a route to the full table may serve a meeting better than a microscopic sixteen-column sheet. A document used to reconcile amounts, on the other hand, may require every column. Agree on that requirement before making anything disappear.

## Read the second page as a reader would

Check that you can identify the column above a value on page two. Look for the rightmost marker and the last row, then copy a sample code out of the PDF. Those checks tell you more than a first page that happens to look tidy.

Treat print styles as instructions for a different reading surface. Success means the reader can find the complete row, recognise its headings and recover the original values without a hidden scrollbar.

Related reading: [Why the first printed page of a web article deserves its own preview](https://lijiabao.dev/en/articles/print-styles-article-first-page-preview/) · [How should long web addresses wrap without changing the destination?](https://lijiabao.dev/en/articles/wrap-long-urls-without-changing-link-targets/)
