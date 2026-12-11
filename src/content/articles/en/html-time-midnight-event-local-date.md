---
title: "Which date belongs in HTML when an event crosses midnight?"
description: "An overnight event needs a dated start and a dated end. A Friday-night billing label can stay on the poster while the end time belongs to Saturday."
date: 2026-12-11
tags: ["Web development", "HTML", "Dates and times"]
draft: false
sources:
  - title: "<time> HTML time (date) element - HTML | MDN"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/time"
  - title: "HTML Standard"
    url: "https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-time-element"
---

Suppose a venue in Taipei sells a Friday-night show. Doors open at 11:30 p.m. on December 11, 2026, and the listed end time is 1 a.m. on December 12. If an editor copies “Friday” into both date fields, the event appears to end before it starts. Keep the familiar billing label, but give each endpoint its own calendar date. The following example is a test fixture, not a real booking.

![A calendar and a clock sit beside a laptop in the evening.](../../../assets/articles/html-time-midnight-event-local-date/en-hero.webp)

## Write the example before writing the markup

Put the start on one line and the finish on another. Include the place whose clock you are reading. In this case the two lines are Friday, December 11 at 23:30 in Taipei, and Saturday, December 12 at 01:00 in Taipei. Subtract the times with those dates in mind and you get ninety minutes. That small calculation makes a more revealing test than checking that two clock-shaped strings appear on the page.

## Give each endpoint its own element

An HTML time element can pair a readable label with a machine-readable value. For the opening, use `<time datetime="2026-12-11T23:30:00+08:00">Fri, Dec 11 at 11:30 p.m.</time>`. For the finish, use `<time datetime="2026-12-12T01:00:00+08:00">Sat, Dec 12 at 1 a.m.</time>`. Mark up the words between them as ordinary text. Putting both timestamps into one datetime attribute with a dash between them does not create an interval. Keeping the elements separate also gives an editor a straightforward place to correct just one of them.

## Choose an offset that belongs to the event

The offset in this example describes the local clock on the stated date. A trailing Z would describe UTC. Substituting it for +08:00 without changing the clock reading would move the actual event. For a different venue or date, look up the applicable time zone before producing the value. If the page displays a viewer-local time as a convenience, label it clearly and retain the venue time somewhere the reader can find.

## Read the closing line out of context

A ticket email, search card, or copied paragraph may not carry the large Friday heading above the timetable. Read only the string that gives the end. Can someone tell that it falls on Saturday? Make sure the visible words carry that distinction. A calendar icon or a different background color does little for someone reading plain text. If the organizer has not announced a finish time, say so and leave out the value instead of quietly guessing when the audience will leave.

## Test the export separately from the page

The browser will not build a calendar invitation just because it finds two time elements. An export feature has its own mapping from the event record to its start and end fields. Download the invitation and inspect the dates using the same overnight fixture. A new midnight boundary, a venue in a different zone, and a daytime show make a compact set of contrasting cases. In each case, check the event duration as well as what the labels say.

A Friday-night title can be an accurate description of a cultural event and an incomplete description of its end date. Give readers the title they recognize, and give every tool that consumes the schedule two complete endpoints.

Related reading: [An API request timed out. Check the result before retrying.](https://lijiabao.dev/en/articles/api-timeout-retry-idempotency-result-lookup/) · [Sitemap lastmod should not become today on every build](https://lijiabao.dev/en/articles/sitemap-lastmod-content-updates/)
