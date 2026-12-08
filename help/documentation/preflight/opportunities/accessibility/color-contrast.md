---
title: Preflight Color Contrast Audit
description: Learn about the Color contrast audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Color contrast audit

The **Color contrast** audit identifies text that doesn't have enough contrast against its background, and links within text that only a similar color sets apart from the surrounding text.

## Why it matters

Text with low contrast is hard to read for people with low vision or color blindness, for older readers, and for anyone reading in bright light or on a low-quality screen. Links that differ from the surrounding text only by color can't be found by people who can't tell the colors apart. Enough contrast and a visual cue beyond color make content readable for everyone.

## What the audit checks

The audit reports an opportunity for each of the following problems:

* **Insufficient text contrast:** text whose contrast ratio against its background is below 4.5:1, or below 3:1 for large text (at least 24 pixels, or at least about 18.7 pixels when bold). The list of what to fix shows the measured contrast ratio, the foreground and background colors, the font size and weight, and the expected ratio.
* **Links distinguished only by color:** links inside a paragraph or other block of text that have no underline or other visual cue, and whose color has a contrast ratio below 3:1 against the surrounding text.

The audit covers the following WCAG success criteria: 1.4.1 Use of Color; 1.4.3 Contrast (Minimum).

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.
* Contrast is measured from the colors the page renders with, from style sheets and inline styles alike.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Color contrast audit doesn't generate AI suggestions.

## If a flagged element looks correct to you

If an opportunity doesn't match what you expect, one of the following is usually the reason:

* **The color comes from your theme or a shared component.** Text and link colors are often set in the site's style sheets, so the same issue appears on every page that uses them. Fixing the style resolves the issue everywhere.
* **The text is part of a logo or is purely decorative.** WCAG doesn't require contrast for logos and decorative text, but the audit can't tell them apart from other text. If the text is a logo or decorative, you can leave it as it is.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Text over images, gradients, or overlapping elements:** when the background color can't be determined automatically, the result needs review and Preflight doesn't report it. Check the contrast of such text manually.
* **Text in images:** text that is part of an image isn't checked.
* **Other states:** only how the page looks when it loads is checked. Colors on hover, on focus, and in other states aren't.
* **Frames:** content inside frames (`<iframe>`) isn't checked.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Color contrast** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Insufficient text contrast:** darken the text or lighten its background, or the reverse, until the contrast ratio meets the expected ratio. When the color comes from your theme, change it there.
    * **Links distinguished only by color:** underline links within text, or add another visual cue that doesn't rely on color.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
