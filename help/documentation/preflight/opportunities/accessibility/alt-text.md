---
title: Preflight Alt Text Audit
description: Learn about the Alt text audit in Preflight for AEM Sites Optimizer.
badgePreflightAccessibility: label="Preflight - Accessibility" type="Caution" url="../accessibility.md" tooltip="Preflight - Accessibility"
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
---
# Preflight - Alt Text audit

The **Alt text** audit identifies images on your page whose alternative text is missing or needs attention, so you can address them before publishing.

## Why it matters

Alternative text provides a text equivalent of an image’s content and purpose, enabling people who rely on screen readers to understand visual content and navigate your page effectively. Without it, informative images can create significant accessibility barriers. Alt text also helps search engines understand and index images, improving content discoverability and search performance.

## What the audit checks

The audit reviews images with a missing or empty `alt` attribute. It evaluates each image's role and relevance within the page to determine whether it needs descriptive alternative text or should be marked as decorative, in accordance with the [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/TR/WCAG21/).

* **Informative images:** images that convey information need alternative text that describes their content and purpose in context. An informative image with a missing or empty `alt` attribute is reported.
* **Decorative images:** images that do not convey information should have an empty `alt` attribute (`alt=""`) so screen readers skip them. A decorative image that already has `alt=""`, or that is hidden from screen readers, is not reported. A decorative image with no `alt` attribute at all is reported with the suggestion `alt=""`, because screen readers may otherwise announce its file name. Some decorative images without an `alt` attribute are not reported; see [Known limitations](#known-limitations).
* **Images that are the only content of a link:** the image's alternative text gives the link its name, so Preflight never suggests `alt=""` for it. When such an image has no `alt` attribute and appears decorative, Preflight reports it without a suggestion and asks you to describe where the link goes, for example "Home".

Each opportunity shows a **Description** of the issue, the related **WCAG Rule**, [1.1.1 Non-text Content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html), and its **WCAG Level**, A. A thumbnail of the affected image appears in the **Element: Image** section. Use the instance navigator to review the images that need attention.

## How images are checked

The audit reads the page you are editing and checks each `<img>` element. An image has **missing** alt text when it has no `alt` attribute, and **empty** alt text when its `alt` attribute has no value (`alt=""`).

An empty `alt` attribute alone does not mark an image as decorative. To determine whether an image is decorative, the audit considers the following signals:

* **Accessibility markup:** `aria-hidden="true"`, `role="presentation"`, or `role="none"` on the image or on an element that contains it.
* **Layout and tracking images:** tracking pixels and beacons, map tiles, and small icons within navigation.
* **Redundancy with nearby text:** a heading, caption, label, or link text that already conveys the image's meaning. For example, a small icon inside a link whose text already names the destination adds nothing for screen reader users.
* **Image function:** whether the image is needed to understand or use the page, for example as the only content of a link.
* **Visual content and page context:** when available, AI visual analysis examines the image and its surrounding content to judge whether it conveys information or only provides visual styling, such as a spacer or background pattern.

## Suggestions

For each identified issue, Preflight can suggest descriptive alternative text for the image. It uses AI vision models to analyze the image and generate a description that reflects its content and role within the page, or reuses the asset's existing description from AEM Assets when one is available. When available, the **Suggestion** section shows this suggested alternative text and includes a rationale explaining the recommendation.

For a decorative image with no `alt` attribute, the suggestion is `alt=""`, with a short explanation.

Recommendations are intended to be concise, relevant, and aligned with accessibility best practices. Review each suggestion and edit the text as needed before applying it in your authoring environment. Ensure the text accurately describes the image's purpose in its page context. Include relevant keywords only when they fit naturally, and avoid keyword stuffing.

### Suggestion progress

The **Alt text** audit appears in the results dashboard as soon as Preflight finds the images, while suggestions are still being generated. Until they are ready, the audit shows **Checking…**; open it to follow the progress. Each opportunity shows **Generating suggestion…** until its suggestion is ready.

Preflight generates suggestions within a time limit for the page. When a suggestion isn't available, the **Suggestion** section explains why, for example:

* The suggestion could not be generated in time.
* The image could not be downloaded or accessed.
* The image is too large, or its format is not supported.
* No suitable suggestion was found, for example because the generated text didn't meet quality checks.
* Suggestions could not be generated for any image on the page.

If the analysis judges an image to be decorative while you are viewing it, its opportunity updates. An image with empty alt text is no longer an opportunity, because `alt=""` is already correct. An image with no `alt` attribute shows the suggestion to add `alt=""`.

## Known limitations

* **Image elements:** only `<img>` elements are checked. CSS background images, inline `<svg>` elements, and non-`<img>` elements with `role="img"` are not checked.
* **Image formats and locations:** only JPEG, PNG, GIF, WebP, BMP, TIFF, and SVG files, and image URLs without a file extension, are checked. Images in other formats, such as AVIF, images embedded as data URIs, and images served from AEM client libraries (`/etc.clientlibs/` or `/etc/designs/`) are not checked.
* **SVG files:** SVG image files referenced by `<img>` elements are analyzed like other images. An SVG sprite reference that points to one symbol in a larger file, such as `icons.svg#cart`, is reported without a suggestion.
* **Hidden images:** images hidden by recognized inline CSS styles or supported hiding classes, on the image or on an element that contains it, are skipped. Images hidden in other ways, for example by a stylesheet rule or the `hidden` attribute, may still be reported.
* **Decorative images without alt text:** small icons within navigation, and some icon, logo, and thumbnail images recognized by their file name, are treated as decorative and are not reported, even when they have no `alt` attribute, unless the image is the only content of a link. Make sure these images have `alt=""`.
* **Links whose only image has empty alt text:** when an image that is the only content of a link has `alt=""` and is judged decorative, it is not reported, even though the link then has no name for screen reader users. Check that such links have alternative text that describes where they go.
* **Repeated images:** the same image URL is reported at most once per page, even when it appears in multiple places. Review the alternative text at each occurrence to ensure it fits that context.
* **Existing alt text:** images that already have non-empty alternative text are not checked for its quality or accuracy. Alternative text that contains only spaces is not reported either. Review that text manually to ensure it conveys the image's content and purpose.
* **GIFs:** animation analysis is not currently supported. Until it is supported, the audit treats images with a .gif file extension as decorative and excludes them from the findings, regardless of their content, unless the GIF has no `alt` attribute and is the only content of a link. WCAG 1.1.1 applies to all non-text content, animated or not. Review GIFs manually and provide descriptive alternative text for those that convey information. Use `alt=""` only for purely decorative GIFs.

## How to resolve

1. In the results dashboard, expand **Accessibility** and select **Alt text** to review its opportunities.
1. Review the issue and any suggested alternative text. Use **Highlight on page** to locate the affected image. If highlighting is unavailable, use the thumbnail in the **Element: Image** section to identify it.
1. Update the image's alternative text in your authoring environment:
    * For an informative image, add a concise description that conveys the image's content and purpose in the context of the page.
    * For a decorative image, add an empty `alt` attribute (`alt=""`).
    * For an image that is the only content of a link, describe where the link goes.
1. Run **Reanalyze** to check the page again after making changes.

In the AEM Sites Page Editor and Adobe Managed Services, highlighting requires **Edit mode**. In the Universal Editor, the image must be part of editable content; if the image itself isn't directly editable, Preflight highlights its nearest editable block instead. For more information, see [Highlight on page](../../audit-results.md#highlight-on-page).

To learn how to review and resolve opportunities, see [Audit results in Preflight](../../audit-results.md). For the website-wide opportunity in Sites Optimizer and its optimization workflow, see [Missing alt text opportunity](/help/documentation/opportunities/missing-alt-text.md).
