---
title: "Should Chinese pronunciation guides be images? Using native HTML ruby"
description: "A native HTML ruby element can keep a Chinese name searchable while showing its reading. Test copying, zoom and speech separately."
date: 2026-12-05
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "MDN Web Docs: The Ruby Annotation element"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/ruby"
  - title: "W3C Internationalization: Ruby markup"
    url: "https://www.w3.org/International/questions/qa-ruby"
---

A reader encounters an unfamiliar place name in a local history. They want to pronounce it and paste the characters into a catalogue. A ruby annotation can preserve both operations without baking the only legible copy of the name into an image.

![Large and small printing blocks distinguish base text from its reading aid.](../../../assets/articles/ruby-annotation-for-selectable-chinese-text/en-hero.webp)

## What belongs in a ruby annotation?

Annotate the unfamiliar word, not every character in the paragraph. Establish which reading the publication actually supports. A beautifully set phonetic guide is still a claim about pronunciation, and a disputed reading may need a source or an editorial note.

## Keep the characters and their reading together

Inside a ruby element, put the base text first and its reading in an rt element. For example, the surname 甄 can carry the Bopomofo reading ㄓㄣ. Keeping that relationship in HTML gives the browser information it would not have in a pair of unrelated positioned spans.

## When do the parentheses appear?

Place a left and a right parenthesis in separate rp elements on either side of the rt element. A browser without ruby layout can show the name followed by its reading in parentheses. In a browser that renders ruby, those fallback parentheses are normally hidden.

## Can the ruby annotation survive a narrow column?

Open the page on a phone-sized viewport and increase text size. Watch where a long name wraps, whether its reading still belongs to the intended characters and whether a fixed line height clips the small text. A desktop screenshot alone cannot answer those questions.

## What lands in the search box?

Select the name, paste it into a plain text field and inspect the result. Depending on the selection and browser, a ruby annotation may contribute extra text to the clipboard. If an archive expects only the original characters, a separate plain-text name can be a practical addition.

## Listen in the environment your readers use

Record the browser, screen reader, language and voice. Check whether the name, reading, both or neither are spoken. Fallback parentheses address display support. They do not prescribe speech behaviour across products.

The test for a useful ruby annotation is small enough to repeat on every template: find one unfamiliar name, read its pronunciation, then look it up using the original characters.

Related reading: [no-cache does not mean no storage: tracing stale browser and CDN responses](https://lijiabao.dev/en/articles/cache-control-no-cache-browser-cdn-revalidation/) · [Sitemap lastmod should not become today on every build](https://lijiabao.dev/en/articles/sitemap-lastmod-content-updates/)
