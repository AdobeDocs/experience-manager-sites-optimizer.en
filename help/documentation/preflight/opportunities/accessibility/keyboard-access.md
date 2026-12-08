---
title: Preflight Keyboard Access Audit
description: Learn about the Keyboard access audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Keyboard access audit

The **Keyboard access** audit identifies scrollable areas that people who use a keyboard can't reach or scroll.

## Why it matters

Many people navigate the web with a keyboard instead of a mouse, including people with motor impairments, people who use screen readers, and people who use switch devices. They move through a page with the Tab and arrow keys, so content that can't receive keyboard focus is content they can't use.

## What the audit checks

The audit reports an opportunity for the following problem:

* **Scrollable areas without keyboard access:** an area with its own scroll bar that can't receive focus and contains nothing focusable, so keyboard users can't scroll it.

The audit covers the following WCAG success criteria: 2.1.1 Keyboard.

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Keyboard access audit doesn't generate AI suggestions.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Checks that need review:** some issues can only be confirmed by a person, and Preflight doesn't currently report them: whether the page offers a skip link, landmarks, or headings to bypass repeated blocks, and images that use a server-side image map (the `ismap` attribute), whose links work only with a mouse.
* **Focus order, visible focus, and keyboard traps:** these aren't checked automatically. Test them by moving through the page with the Tab key.
* **Frames:** content inside frames (`<iframe>`) isn't checked, so a frame with `tabindex="-1"` that keeps its focusable content out of the tab order isn't reported.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Keyboard access** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Scrollable area:** make the area focusable, for example with `tabindex="0"` and an accessible name, or make sure it contains focusable content.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
