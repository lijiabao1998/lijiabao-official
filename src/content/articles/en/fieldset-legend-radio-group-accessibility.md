---
title: "Whose Yes or No is it? Giving every form group a question"
description: "Two adjacent Yes/No questions look clear until a user navigates by control. Give each question a name, keep its answers exclusive, and test the submitted values."
date: 2026-11-28
tags: ["Web development", "HTML", "Accessibility"]
draft: false
sources:
  - title: "W3C WAI tutorial on grouping controls"
    url: "https://www.w3.org/WAI/tutorials/forms/grouping/"
  - title: "W3C Technique H71 on fieldsets and legends"
    url: "https://www.w3.org/WAI/WCAG22/Techniques/html/H71"
---

Imagine registering for an event. One question asks whether you need a vegetarian meal. The next asks whether you want email updates. Both offer Yes and No. A sighted reader can use position and spacing to match an answer to its question. A person moving from control to control needs another way to tell which Yes they have reached. A form group lets the question travel with its answers.

![A paper questionnaire and a laptop display two distinct groups of choices on an editor’s desk.](../../../assets/articles/fieldset-legend-radio-group-accessibility/en-hero.webp)

## What should a form group be called?

Start with the actual question. “Would you like email updates?” works when followed by either answer. “Additional options” leaves the reader with the same puzzle as before. Try reading the question and a single answer aloud without the rest of the page. This also catches questions that pack two decisions into one sentence, such as a request to confirm the meal and accept updates at the same time. Split those decisions before deciding how to mark them up.

## Use a fieldset and a short legend

For a native radio question, put the related controls inside a fieldset and put the question in its first legend. Give the second question a separate fieldset with a different legend. The browser now has a relationship to expose even if the design uses no visible border. CSS can change the appearance of the fieldset. A decorative box drawn around otherwise unrelated controls does not establish that relationship. The W3C forms tutorial shows a compact version of this pattern.

## Keep the individual labels

The legend supplies context. Each input still needs an accessible label for the answer it represents. When a label uses a for attribute, point it to the unique id of the corresponding input. Reusing a component must not duplicate that id elsewhere on the page. Click the word Yes in the second question as part of your test. If the first question changes, the labels and controls have been connected incorrectly even if the page looks perfect.

## Why can answering one question erase another?

The input name controls native radio exclusivity within the same form. Give the two meal choices the same name, such as meal. Give the two email choices their own name, such as updates. A yes value can occur in each question because those values belong to different fields. Four inputs all named answer can act like one mutually exclusive question despite having two visible headings. A form group with a useful name helps the reader understand the question, but it does not repair a duplicated input name.

## Testing a form group without relying on the layout

Tab into the first question from the preceding field. Confirm that focus is visible and that the expected arrow keys change the selected radio. Continue to the second question and check that the first answer stays selected. Repeat with a screen reader in a supported browser. Listen for the question when entering the set and for an unambiguous answer at each choice. Different combinations may announce the legend at different moments. The test is whether the user can tell what they are answering, not whether each combination recites the same script.

## Test the values in both directions

In a test or preview environment, choose a vegetarian meal and decline email. Inspect the submitted data or confirmation screen for both values. Reverse the choices and submit another test. This can reveal a backend mapping error after the visual and keyboard checks have already passed. Keep this test out of the production registration queue unless there is a designated test path.

A well-named form group makes a small but consequential promise. The Yes a person chooses should belong to the same question they saw, heard, and ultimately answered in the submitted record. That is a more meaningful acceptance test than the presence of two tidy outlines on a screen.

Related reading: [no-cache does not mean no storage: tracing stale browser and CDN responses](https://lijiabao.dev/en/articles/cache-control-no-cache-browser-cdn-revalidation/) · [Why does Show password try to submit the form?](https://lijiabao.dev/en/articles/html-button-type-implicit-form-submit/)
