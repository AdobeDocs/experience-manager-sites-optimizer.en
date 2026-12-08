---
title: Preflight Data Tables Audit
description: Learn about the Data tables audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Data tables audit

The **Data tables** audit checks that table cells which name their headers with the `headers` attribute point to header cells in the same table.

## Why it matters

When a screen reader user moves through a data table, the screen reader announces the headers of each cell, so the user knows what each value means. When headers and cells aren't associated correctly, those announcements are wrong or missing, and the table's data becomes hard to understand.

## What the audit checks

The audit reports an opportunity for the following problem:

* **Headers that refer to the wrong cells:** cells whose `headers` attribute refers to IDs that aren't header cells (`<th>`) in the same table.

The audit covers the following WCAG success criteria: 1.3.1 Info and Relationships.

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Data tables audit doesn't generate AI suggestions.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Header cells without data cells:** header cells that don't describe any data cell can only be confirmed by a person, and Preflight doesn't currently report them.
* **Tables without headers:** data tables that have no header cells at all, and captions written as a table cell, aren't checked.
* **Layout tables:** whether a table is used for layout or for data isn't checked.
* **Frames:** content inside frames (`<iframe>`) isn't checked.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Data tables** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Headers that refer to the wrong cells:** make each `headers` attribute refer to the IDs of header cells in the same table, or use `scope` on the header cells instead.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
