# Overview
The smoothness weblib is designed for Multi-Page Apps (MPA), but also provides some Single Page App (SPA) features as a hybrid app is often desired for best user experience.  One of these SPA features is partial page loading, specifically anchors given the class `dialog-opener` result in the referenced content being opening in a dialog upon click, without doing a full page reload.  However, this requires the response from the endpoint to be formatted in a particular way, so it only works if the page being requested supports this partial page format.  The hint that a partial page is being requested is the URL parameter `partial=Y`.  The expectation is that partial page loading is of an app's own pages, not external ones.   External ones would need to follow the response format and Same Origin Policy restrictions would need to be overcome, but in theory external partial pages could work.

## Partial Page Format
Generally each page in a smoothness app extends from a page template that provides the navigation and shared headers/footers.    These templates can be designed to support partial pages for all pages that use them.

[Smoothness Demo Example tag](https://github.com/JeffersonLab/smoothness/blob/655726efd889e6cca530db5adbc2cfd66db9f58b/smoothness-demo/src/main/webapp/WEB-INF/tags/page.tag#L11-L27)

The reason the format separates out CSS, JS, and HTML is such that these resources can be included in the parent page only once.  If a partial page dialog is repeatedly opened and closed on a given parent page without a full page reload we need to avoid appending styles and scripts multiple times.  Styles are idempotent (applying them multiple times has same result as if applied once), but it's a waste to apply multiple times.  JavaScript is not idempotent and applying them multiple times can break pages. 

## Namespaces
When creating pages that are intended to support being loaded as a partial page it is important to prefix CSS rules, HTML element IDs and classes, and JavaScript objects (functions, variables) with a unique name (perhaps the page name).   Otherwise, collisions may occur in the parent page.
