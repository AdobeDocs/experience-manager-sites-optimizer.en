---
title: Preflight Page Language and Title Audit
description: Learn about the Page language and title audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Page language and title audit

The **Page language and title** audit checks that the page has a title, and that the language of the page, and of any parts in another language, is identified correctly.

## Why it matters

Screen readers use a page's language to choose how to pronounce its text. A missing or wrong language can make the content read in the wrong accent or become impossible to understand. The page title is the first thing a screen reader announces, and it identifies the page in browser tabs, bookmarks, and search results.

## What the audit checks

The audit reports an opportunity for each of the following problems:

* **Missing page title:** the page has no `<title>` element, or it is empty.
* **Missing page language:** the `<html>` element has no `lang` attribute.
* **Invalid language:** a `lang` attribute on the `<html>` element or on another element isn't a valid language code, for example `lang="english"` instead of `lang="en"`.
* **Conflicting languages:** the `lang` and `xml:lang` attributes on the `<html>` element name different languages.

The audit covers the following WCAG success criteria: 2.4.2 Page Titled; 3.1.1 Language of Page; 3.1.2 Language of Parts.

## How the page is checked

* The audit checks the page as it renders without the editor, in a desktop-size browser window (1920 × 1080 pixels).
* The whole page is checked, including content from the page template, such as the header, navigation, and footer, and content that scripts add to the page, such as a cookie banner.
* Content inside frames (`<iframe>`), such as embedded videos, forms, and maps, isn't checked.

## Suggestions

Each opportunity includes a **Description** of the issue, the related **WCAG Rule**, which links to the W3C explanation of the success criterion, and its **WCAG Level**. Below them, a list such as **Fix any of the following** explains what to change. The Page language and title audit doesn't generate AI suggestions.

## If a flagged value looks correct to you

The page title and the `<html>` element come from your page properties or metadata and your site's page template, not from the page content. If the value looks correct in the page properties, check how the template writes it into the page.

## Known limitations

* **Automated checks only:** the audit finds issues that can be detected automatically. A page with no opportunities isn't necessarily fully accessible, so test the page manually as well, for example with a keyboard and a screen reader.
* **Title quality:** the audit checks that the page has a title, not that it is descriptive or unique. The [Metatags](../seo/metatags.md) audit reviews the title's length.
* **Language accuracy:** a valid language code that doesn't match the content, for example `lang="en"` on a page written in French, isn't detected.
* **Parts in another language:** only `lang` attributes that are present are checked. Text in another language that has no `lang` attribute isn't detected.
* **Universal Editor highlighting:** highlighting is not yet supported for this audit. Use the element's text or CSS selector to locate it.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Page language and title** to review its opportunities.
1. Review the description, the WCAG rule, and the list of what to fix. Use the instance navigator to step through each affected element.
1. Locate the element with **Highlight on page**, or with the text or CSS selector shown in the **Element** section.
1. Update the page content, component, or template responsible for the issue:
    * **Page title:** give the page a title that describes its content, in the page properties.
    * **Page language:** set the page's language so the `<html>` element has a valid `lang` attribute, such as `en` or `fr-CA`.
    * **Parts in another language:** use a valid language code in the `lang` attribute of the element that contains them.
    * **Conflicting languages:** make the `lang` and `xml:lang` attributes name the same language, or remove `xml:lang`.
1. Run **Reanalyze** to check the page again after making changes.

How **Highlight on page** works depends on where you run Preflight:

* **Edge Delivery Services:** when Preflight can find the element on the page, it scrolls to the element and outlines it.
* **AEM Sites Page Editor and Adobe Managed Services (AMS):** when Preflight can find the element on the page, it scrolls to the element and outlines it. Highlighting requires **Edit mode**.
* **Universal Editor:** highlighting is not yet supported for this audit. Use the text or CSS selector in the **Element** section to find the element.

For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md).
