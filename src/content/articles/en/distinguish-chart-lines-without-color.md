---
title: "How to tell three chart lines apart without relying on color"
description: "How to label three intersecting series with strokes, markers and names that still make sense on a phone or on paper."
date: 2026-12-02
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "W3C technique G111, using color and pattern"
    url: "https://www.w3.org/WAI/WCAG21/Techniques/general/G111"
---

A traffic chart has three series. On Thursday the mobile and desktop lines cross. On Friday one climbs sharply. If you print the chart in black and white, can a colleague still name the rising series? Distinct line patterns give the reader a way to answer without having to guess what blue or green used to mean.

![A hand traces a line on a printed chart beside a headset and a laptop.](../../../assets/articles/distinguish-chart-lines-without-color/en-hero.webp)

## Choose line patterns at the size people will actually see

Try a solid stroke, a long dash, and a stroke with visible circular markers. Follow each series through an intersection. Two subtly different dashes that look elegant on a large monitor may both look dotted when the chart is squeezed into a report column.

## Put each name where the eye needs it

A short label at the right end of each line saves a trip back to the legend. If two endpoints nearly coincide, leave room for labels and use a short leader to connect each one to its endpoint. A label directly on the last data point can hide the change you want the reader to notice.

## Test the crossing, not just the legend

Turn color off temporarily. Starting on the left, trace the desktop series past Thursday without moving back to the legend. If the next segment is ambiguous, strengthen the line patterns or add a consistent marker shape to each series. Changing markers halfway through would introduce a new ambiguity.

## Give exact values a home of their own

A sentence can say that mobile traffic overtook desktop on Friday. A small data table can tell someone exactly how many visits each device contributed that day. These solve different reading tasks. A paragraph listing every number makes a poor substitute for a table.

## Review the narrow and printed versions

Open the result at its published width. Short segments may lose their dashes, labels can overlap, and a tooltip that helps on a desktop will disappear on paper. Keep the identifying information visible before anyone has to hover or touch the chart.

## What do line patterns cover in an accessibility review?

W3C technique G111 describes pairing color with a pattern so that information survives the loss of color. That addresses how series are distinguished. The chart still needs a useful text alternative, and any interactive controls need their own accessibility review.

My final test is a question for a reader who has not seen the design. Which series rises after Thursday, and how do you know? If the answer points to a name and the line patterns, the chart communicates its own key.

Related reading: [Image alt text and visible captions are different CMS outputs](https://lijiabao.dev/en/articles/image-alt-text-visible-caption-field-mapping/) · [Whose Yes or No is it? Giving every form group a question](https://lijiabao.dev/en/articles/fieldset-legend-radio-group-accessibility/)
