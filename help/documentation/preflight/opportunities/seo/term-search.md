---
title: Preflight Term search audit
description: Learn how the Term search audit in Preflight finds configured words and phrases and recommends replacements before publishing.
badgePreflightSEO: label="Preflight - SEO" type="Caution" url="../seo.md" tooltip="Preflight - SEO"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Term search audit

The **Term search** audit finds words and phrases that your organization or site has configured for review before publishing. For example, you can flag placeholder text such as `TBD`, an outdated product name, or terminology that your organization wants authors to replace. Each term can have an optional recommended replacement.

## Why it matters

Outdated names, unfinished copy, and inconsistent terminology can reach readers through more than the visible page. They can also appear in search results, social sharing previews, image descriptions, and accessibility labels. Term search helps you find these occurrences while you are still editing the page.

## Before you start

Manage search terms and optional recommended replacements on the **Preflight Settings** page in AEM Sites Optimizer. See [Preflight audit settings](../../audit-settings.md#term-search-search-terms) for configuration instructions, limits, permissions, and how site and organization terms combine.

There are no built-in search terms. When the audit is enabled but neither your organization nor your site has terms configured, Preflight shows it as passed. This result means there was nothing to search for, not that the page was checked against a default list.

## What the audit checks

The audit searches the authoring HTML of the current page. It checks:

* Page text, including headings, paragraphs, links, lists, and table cells.
* User-facing text attributes, such as image alt text, accessibility labels and descriptions, form field placeholders, and tooltips.
* The page title.
* Text metadata, such as the meta description and social sharing titles, descriptions, and image alt text.

Content that is hidden or marked as hidden from assistive technologies is still checked, because it may be revealed later, such as in a menu or dialog. Scripts, styles, template contents, and hidden input fields are not checked.

## How the text is matched

Search text is treated as literal text, not as a regular expression or a wildcard pattern.

* **Case:** matching ignores uppercase and lowercase differences. For example, `TBD` also matches `tbd`.
* **Whole words:** for languages that use spaces between words, a term does not match inside a longer word. For example, `Ford` does not match `Afford` or `Stanford`.
* **Phrases:** words in a configured phrase can be separated by spaces, line breaks, or HTML elements, or have no whitespace between them. For example, `Old Product` also matches `OldProduct`.
* **Languages without word spaces:** terms in scripts such as Chinese and Japanese can match within running text without spaces around the term.

The audit reports matching locations, rather than a count of every repetition within the same text. One term can have several instances across the page, and one element can contain more than one configured term.

## How to resolve

1. [Run Preflight](../../audits.md) on the page that you are editing.
1. Expand **SEO** in the results dashboard, then select **Term search** when it reports opportunities.
1. Use **Previous instance** and **Next instance** to review the matching locations.
1. Check **Details** for the configured term that was found. **Recommendation** shows the configured replacement, or asks you to review the text when no replacement was provided. The **Element** section shows the affected text or selector.
1. Select **Highlight on page** where available to locate the affected element.
1. Edit the content in your authoring environment. Review the recommendation in context before replacing or removing the text, especially in image descriptions, accessibility labels, and metadata.
1. Select **Reanalyze** to check the updated page.

Term search provides recommendations only. It does not automatically replace text or apply an AI-generated rewrite. For more information about navigating results, see [Audit results in Preflight](../../audit-results.md).

## Known limitations

* **Configured terms only:** a passed result does not rule out other placeholder text or inappropriate terminology that is not in the configured list.
* **Highlight on page:** page titles, metadata, and hidden content may not have a visible element to highlight. Use **Details** and the **Element** section to locate and edit the content.
* **Large result sets:** the audit lists up to 10,000 matching locations across all terms on a page. If results are limited, **Details** indicates how many findings are listed for the affected term. Update the matching content and run the audit again to see the remaining findings.
