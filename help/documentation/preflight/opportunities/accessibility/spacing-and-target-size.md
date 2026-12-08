---
title: Preflight Spacing and Target Size Audit
description: Learn about the Spacing and target size audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Spacing and target size audit

The **Spacing and target size** audit checks that people can adjust text spacing and zoom the page, and that touch targets are large enough or have enough space around them.

## Why it matters

People with low vision zoom in or enlarge text, and people with dyslexia often increase letter, word, or line spacing to read more easily. People with motor impairments, and anyone using a touchscreen, need controls that are large enough to activate without hitting a neighboring control by mistake.

## What the audit checks

The audit reports an opportunity for each of the following problems:

* **Text spacing locked by inline styles:** `letter-spacing`, `word-spacing`, or `line-height` set with `!important` in an element's `style` attribute to less than the spacing WCAG says people must be able to apply (letter spacing 0.12 times the font size, word spacing 0.16 times, and line height 1.5 times), which prevents people from increasing it with their own style sheet. Line height is checked only on text that wraps onto more than one line.
* **Zoom disabled:** a viewport `<meta>` element with `user-scalable=no` or a `maximum-scale` below 2, which prevents zooming.
* **Small touch targets:** buttons, links, and other controls smaller than 24 by 24 CSS pixels that don't have enough space around them. WCAG exceptions, such as links within a sentence, apply.

The audit covers the following WCAG success criteria: 1.4.4 Resize Text; 1.4.12 Text Spacing; 2.5.8 Target Size (Minimum).

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.
* Target sizes are measured at the desktop window size of 1920 × 1080 pixels.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Spacing and target size audit doesn't generate AI suggestions.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Desktop size only:** mobile and tablet layouts aren't checked, so controls that are smaller on small screens aren't reported.
* **Spacing in style sheets:** spacing locked with `!important` in a style sheet, rather than in an inline `style` attribute, isn't reported.
* **Reflow and text resizing:** how the page reflows at high zoom levels or with enlarged text isn't checked.
* **Frames:** content inside frames (`<iframe>`) isn't checked.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Spacing and target size** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Text spacing:** remove `!important` from inline `letter-spacing`, `word-spacing`, and `line-height` styles, or set them to at least the WCAG values.
    * **Zoom:** remove `user-scalable=no` and any `maximum-scale` below 2 from the viewport `<meta>` element.
    * **Small touch targets:** make the control at least 24 by 24 CSS pixels, or add space around it so that its target doesn't overlap a neighboring one.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
