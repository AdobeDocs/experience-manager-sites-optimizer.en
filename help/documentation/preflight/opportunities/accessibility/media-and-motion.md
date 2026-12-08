---
title: Preflight Media and Motion Audit
description: Learn about the Media and motion audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Media and motion audit

The **Media and motion** audit identifies content that moves, blinks, or refreshes on its own.

## Why it matters

Moving and blinking content distracts people with attention and cognitive disabilities and can be hard to read. A page that refreshes or redirects on a timer can move people away before they finish reading, and can make screen reader users lose their place.

## What the audit checks

The audit reports an opportunity for each of the following problems:

* **Blinking and scrolling text:** `<blink>` and `<marquee>` elements.
* **Timed refresh:** a `<meta http-equiv="refresh">` element that reloads the page or redirects to another page after a delay.

The audit covers the following WCAG success criteria: 2.2.1 Timing Adjustable; 2.2.2 Pause, Stop, Hide.

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Media and motion audit doesn't generate AI suggestions.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Captions:** whether videos have captions needs a person to review, and Preflight doesn't currently report it. Audio descriptions and transcripts aren't checked either.
* **Autoplaying audio:** `<video>` and `<audio>` elements that play sound automatically can only be confirmed by a person, and Preflight doesn't currently report them. Make sure people can stop or mute audio that plays for more than 3 seconds.
* **Animations and carousels:** CSS animations, animated images, auto-advancing carousels, and other moving content aren't checked. Make sure people can pause, stop, or hide them.
* **Frames:** media players embedded in frames (`<iframe>`), such as embedded videos, aren't checked.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Media and motion** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Blinking and scrolling text:** replace `<blink>` and `<marquee>` with static content, or with motion that people can pause.
    * **Timed refresh:** remove the delayed refresh. Redirect on the server instead, or let people choose when to continue.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
