---
title: "How do you show upload progress when the total size is unknown?"
description: "An upload can report useful progress without a percentage. Keep unknown totals, zero bytes sent, and server-side processing distinct with the native HTML progress element."
date: 2026-12-12
tags: ["Web development", "HTML", "Progress indicators"]
draft: false
sources:
  - title: "MDN HTML progress element"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/progress"
  - title: "HTML Living Standard, the progress element"
    url: "https://html.spec.whatwg.org/multipage/form-elements.html#the-progress-element"
---

If an upload reports eight million bytes sent and gives you no total, show “8 MB sent” and leave the progress bar indeterminate. The same byte count could mean that four fifths of a small transfer have finished or that a much larger one has barely started. A percentage would tell the person watching the screen more than the application knows.

![Two progress bars on a laptop beside an open notebook.](../../../assets/articles/progress-without-known-total/en-hero.webp)

## What does the counter measure?

Imagine a CSV importer that lets a user choose a file, adds some form fields, and uploads the whole request. The file picker knows the size of the CSV. The upload event might describe the bytes of the multipart request, including its other fields. Dividing the latter by the former mixes two measurements. Even a carefully rounded percentage can go past 100.

For an individual upload event, check `lengthComputable` and require a positive `total` before using `loaded` and `total` together. For a batch, decide how to count retries. Sending the same chunk twice increases network traffic without adding another chunk to the finished file.

## Give zero a meaning of its own

A transfer with a known total and no bytes sent yet can legitimately show zero. An operation with an unknown total needs a different representation. The HTML progress element lets you preserve the distinction by omitting the `value` attribute for indeterminate progress.

Start with `<label for="transfer">Uploading attachments</label>` and `<progress id="transfer"></progress>`. Keep the latest byte count in a visible line next to the control. This lets someone who cannot see the animation check whether the number is moving.

## Handle the first usable total

Suppose the third event reports eight million bytes sent out of ten million. Set the maximum to the total first, then set the value to the number sent. The browser can display the right fraction immediately. Without an explicit maximum the default is one, so a raw byte count on its own can make a new upload look complete.

The transition in the other direction is easy to miss. If a second upload starts with an unknown total, call `bar.removeAttribute("value")`. Changing only the filename can leave the previous transfer’s full bar on the screen.

## What happens after the last byte?

A server can receive every byte and reject the CSV because a required column is missing. At the end of the transfer, switch the message to “Upload finished. Waiting for import results.” If the server queues the job, use the job status to decide when to announce success. Keep the receipt available if the connection drops during that wait.

## Test the second upload in the same tab

I use two files for this check. The first has a known size and fails validation after the transfer. The second has no computable total and imports successfully. I leave the page open between the two attempts.

A person watching should be able to explain why the first file failed despite a full bar, see that the second file is moving, and know which records made it into the system. That is a useful test of the progress display even when neither operation takes very long.

Related reading: [A missing frontend environment variable is not a reason to expose a secret](https://lijiabao.dev/en/articles/frontend-public-env-secrets-build-time-boundary/) · [Hidden, aria-hidden and inert solve different interface problems](https://lijiabao.dev/en/articles/hidden-aria-hidden-inert-visibility-accessibility/)
