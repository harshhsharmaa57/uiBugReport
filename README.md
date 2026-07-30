# Mobile Navigation UI Bug Report

**Website:** https://sheetal.net/amp/packers-and-movers-bangalore.amp.html  
**Report Date:** 30 July 2026  
**Tested By:** Harsh Kumar Sharma  
**Device Simulated:** iPhone X (375 x 812 px)  
**Browser:** Chromium-based (Desktop DevTools, Mobile Viewport Emulation)  
**Scope:** Hamburger menu navigation behavior and general mobile UI across all linked pages

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Test Environment](#2-test-environment)
3. [Pages Tested](#3-pages-tested)
4. [Bug Reports](#4-bug-reports)
   - [BUG-001: Hamburger menu does not close when tapping outside](#bug-001-hamburger-menu-does-not-close-when-tapping-outside)
   - [BUG-002: "GET FREE QUOTE" button overlaps the open navigation menu](#bug-002-get-free-quote-button-overlaps-the-open-navigation-menu)
   - [BUG-003: No backdrop or overlay appears when the menu opens](#bug-003-no-backdrop-or-overlay-appears-when-the-menu-opens)
   - [BUG-004: Menu pushes page content down instead of overlaying it](#bug-004-menu-pushes-page-content-down-instead-of-overlaying-it)
   - [BUG-005: Fixed top header overlaps the page content](#bug-005-fixed-top-header-overlaps-the-page-content)
   - [BUG-006: "GET FREE QUOTE" sidebar covers body text on the right edge](#bug-006-get-free-quote-sidebar-covers-body-text-on-the-right-edge)
   - [BUG-007: Navigation menu is not reachable after scrolling past it](#bug-007-navigation-menu-is-not-reachable-after-scrolling-past-it)
   - [BUG-008: Mumbai page displays Bangalore branding and hero image](#bug-008-mumbai-page-displays-bangalore-branding-and-hero-image)
   - [BUG-009: Mumbai page footer shows a Delhi address](#bug-009-mumbai-page-footer-shows-a-delhi-address)
   - [BUG-010: Mumbai page URL is inconsistent with other city pages](#bug-010-mumbai-page-url-is-inconsistent-with-other-city-pages)
5. [Summary Table](#5-summary-table)
6. [Recommendations](#6-recommendations)

---

## 1. Executive Summary

A total of **10 bugs** were identified during manual testing of the mobile hamburger navigation on the website. The testing was performed at a 375 x 812 px viewport to simulate a standard mobile phone experience. Every page accessible through the navigation menu was visited and inspected.

Out of the 10 bugs found, **3 are critical**, **3 are major**, and **4 are moderate**. The most important problems are:

- The hamburger menu cannot be dismissed by tapping outside of it, which is a standard expectation for mobile users.
- A fixed "GET FREE QUOTE" button overlaps the navigation menu due to a z-index layering conflict.
- The Mumbai page shows incorrect city branding (Bangalore instead of Mumbai), which is a content-level error.

---

## 2. Test Environment

| Parameter         | Value                                                                 |
|-------------------|-----------------------------------------------------------------------|
| Website URL       | https://sheetal.net/amp/packers-and-movers-bangalore.amp.html         |
| Viewport Size     | 375 x 812 px (iPhone X)                                              |
| Browser           | Chromium-based browser with Mobile Device Emulation enabled           |
| Date of Testing   | 30 July 2026                                                         |
| Testing Method    | Manual exploratory testing focused on hamburger menu and page layouts |

---

## 3. Pages Tested

All five pages accessible through the hamburger navigation menu were tested:

| Page Name                    | URL                                                            | Load Status |
|------------------------------|----------------------------------------------------------------|-------------|
| Home / Packers Bangalore     | sheetal.net/amp/packers-and-movers-bangalore.amp.html          | Loaded      |
| Packers and Movers Bangalore | Same as Home (self-link)                                       | Loaded      |
| Packers Movers Delhi         | sheetal.net/amp/packers-movers-delhi.amp.html                  | Loaded      |
| Advertise With Us            | sheetal.net/amp/advertise.amp.html                             | Loaded      |
| Packers Mumbai               | sheetal.net/amp/packers-movers.amp.html                        | Loaded      |

---

## 4. Bug Reports

---

### BUG-001: Hamburger menu does not close when tapping outside

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Critical                  |
| **Category**     | Interaction / Usability   |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile-sized viewport.
2. Tap the hamburger icon (three-line button) to open the navigation menu.
3. Tap anywhere outside the menu area (for example, on the hero image or body text).

**Expected Result:**  
The navigation menu should close when the user taps outside of it. This is a standard and widely expected behavior on mobile websites.

**Actual Result:**  
The menu stays open. The only way to close it is to tap the hamburger icon again.

**Screenshot:**  
The menu remains fully visible even after tapping on the hero image area above it.

![Menu stays open after tapping outside](screenshots/12_mumbai_menu_no_close.png)

---

### BUG-002: "GET FREE QUOTE" button overlaps the open navigation menu

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Critical                  |
| **Category**     | Layout / Z-index          |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile viewport.
2. Tap the hamburger icon to open the navigation menu.
3. Look at the right edge of the opened menu.

**Expected Result:**  
The navigation menu should appear above all other fixed or floating elements. The "GET FREE QUOTE" tab should either be hidden or placed behind the menu.

**Actual Result:**  
The fixed "GET FREE QUOTE" sidebar button renders on top of the navigation menu. It covers the right portion of the menu, partially hiding the menu items.

**Screenshot (Bangalore page):**

![GET FREE QUOTE overlaps open menu on Bangalore page](screenshots/03_menu_overlap_get_quote.png)

**Screenshot (Delhi page - same issue):**

![GET FREE QUOTE overlaps open menu on Delhi page](screenshots/06_delhi_nav_open.png)

---

### BUG-003: No backdrop or overlay appears when the menu opens

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Major                     |
| **Category**     | Visual / Usability        |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile viewport.
2. Tap the hamburger icon to open the menu.
3. Observe the area behind and around the menu.

**Expected Result:**  
A semi-transparent dark overlay should appear behind the menu to dim the background content. This gives the menu visual focus and signals to the user that the menu is a temporary layer above the page.

**Actual Result:**  
No overlay or backdrop appears. The page content behind the menu is fully visible and there is no visual separation between the menu and the rest of the page.

**Screenshot:**

![No backdrop behind the open menu](screenshots/02_menu_opened.png)

---

### BUG-004: Menu pushes page content down instead of overlaying it

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Major                     |
| **Category**     | Layout                    |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile viewport.
2. Tap the hamburger icon.
3. Watch the content below the menu bar.

**Expected Result:**  
The menu should open as an overlay (using CSS `position: absolute` or `position: fixed`) and float above the page content without moving anything.

**Actual Result:**  
The menu expands inline in the normal document flow. This pushes all content below it further down the page, causing a sudden and jarring layout shift. The user sees the page jump, which is a poor experience.

**Screenshot (Bangalore page - content pushed below the menu):**

![Menu pushes content down on Bangalore page](screenshots/04_bangalore_page.png)

---

### BUG-005: Fixed top header overlaps the page content

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Major                     |
| **Category**     | Layout                    |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile viewport.
2. Observe the top area of the page where the green header bar (WhatsApp icon, phone numbers) is displayed.

**Expected Result:**  
The fixed top bar should not cover any page content. The page body should have enough top padding or margin to account for the header height.

**Actual Result:**  
The fixed green header bar overlaps the top portion of the hero image section. There is no `padding-top` or `margin-top` applied to the body to compensate for the header height.

**Screenshot:**

![Fixed header overlapping the hero image area](screenshots/01_homepage_mobile.png)

---

### BUG-006: "GET FREE QUOTE" sidebar covers body text on the right edge

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Moderate                  |
| **Category**     | Layout                    |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open the Delhi page (or any page with body text) on a mobile viewport.
2. Scroll down to a section with paragraph text.
3. Read the text on the right side of the screen.

**Expected Result:**  
All body text should be fully visible and readable without any obstruction.

**Actual Result:**  
The fixed "GET FREE QUOTE" vertical tab on the right edge of the screen covers the last few characters of some text lines, making them unreadable.

**Screenshot:**

![GET FREE QUOTE tab covering body text on Delhi page](screenshots/05_delhi_page.png)

---

### BUG-007: Navigation menu is not reachable after scrolling past it

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Moderate                  |
| **Category**     | Usability / Navigation    |
| **Pages Affected** | All pages               |

**Steps to Reproduce:**

1. Open any page on a mobile viewport.
2. Scroll down past the "Menu" bar.
3. Try to access the navigation without scrolling back up.

**Expected Result:**  
The navigation should be accessible from any scroll position. This is typically done by making the menu bar sticky (using `position: sticky`) or by placing a fixed hamburger icon in the header.

**Actual Result:**  
The menu bar is an inline element placed in the middle of the page. Once the user scrolls past it, there is no way to access navigation without manually scrolling back up to find it.

**Screenshot (Menu bar visible only at its inline position):**

![Menu is inline and not sticky](screenshots/07_advertise_page.png)

---

### BUG-008: Mumbai page displays Bangalore branding and hero image

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Critical                  |
| **Category**     | Content                   |
| **Pages Affected** | Packers Mumbai page     |

**Steps to Reproduce:**

1. Open the hamburger menu from any page.
2. Tap "PACKERS MUMBAI."
3. Observe the hero image and the branding text at the top of the page.

**Expected Result:**  
The page should display "Packers and Movers Mumbai" with a relevant hero image.

**Actual Result:**  
The hero image and branding text both say "Packers and Movers Bangalore." The Mumbai page appears to be a copy of the Bangalore page template with the city name not updated in the hero section.

**Screenshot:**

![Mumbai page showing Bangalore branding](screenshots/11_mumbai_page_loaded.png)

---

### BUG-009: Mumbai page footer shows a Delhi address

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Moderate                  |
| **Category**     | Content                   |
| **Pages Affected** | Packers Mumbai page     |

**Steps to Reproduce:**

1. Navigate to the Mumbai page.
2. Scroll to the bottom of the page and read the footer address.

**Expected Result:**  
The footer should display a Mumbai office address or at least a generic contact.

**Actual Result:**  
The footer displays "Kapil Vihar, Delhi - 110034" as the address. This is a Delhi address on a page meant for Mumbai users, indicating the template was not properly customized.

---

### BUG-010: Mumbai page URL is inconsistent with other city pages

| Field            | Detail                    |
|------------------|---------------------------|
| **Severity**     | Moderate                  |
| **Category**     | URL Structure / SEO       |
| **Pages Affected** | Packers Mumbai page     |

**Steps to Reproduce:**

1. Compare the URL patterns of all city pages:
   - Bangalore: `/packers-and-movers-bangalore.amp.html`
   - Delhi: `/packers-movers-delhi.amp.html`
   - Mumbai: `/packers-movers.amp.html`

**Expected Result:**  
All city pages should follow a consistent URL pattern, such as `/packers-and-movers-mumbai.amp.html`.

**Actual Result:**  
The Mumbai page URL is `/packers-movers.amp.html`, which does not include the city name. This is inconsistent with the other pages and is not ideal for SEO, as search engines rely on URL keywords to understand page content.

---

## 5. Summary Table

| Bug ID   | Title                                                 | Severity | Category             | Pages Affected |
|----------|-------------------------------------------------------|----------|----------------------|----------------|
| BUG-001  | Menu does not close on outside tap                    | Critical | Interaction          | All            |
| BUG-002  | "GET FREE QUOTE" overlaps the open menu               | Critical | Layout / Z-index     | All            |
| BUG-003  | No backdrop when menu opens                           | Major    | Visual / Usability   | All            |
| BUG-004  | Menu pushes content down instead of overlaying         | Major    | Layout               | All            |
| BUG-005  | Fixed header overlaps page content                    | Major    | Layout               | All            |
| BUG-006  | "GET FREE QUOTE" covers body text on right side        | Moderate | Layout               | All            |
| BUG-007  | Menu not reachable after scrolling past it             | Moderate | Usability            | All            |
| BUG-008  | Mumbai page shows Bangalore branding                  | Critical | Content              | Mumbai         |
| BUG-009  | Mumbai footer shows Delhi address                     | Moderate | Content              | Mumbai         |
| BUG-010  | Inconsistent Mumbai page URL                          | Moderate | URL Structure / SEO  | Mumbai         |

---

## 6. Recommendations

The following changes are suggested to resolve the reported issues:

1. **BUG-001 Fix:** Add a JavaScript event listener on the `document` that detects clicks outside the menu container and closes the menu automatically. This is the standard approach for dismissible mobile menus.

2. **BUG-002 Fix:** Increase the `z-index` of the navigation menu so it renders above the "GET FREE QUOTE" button. Alternatively, hide the "GET FREE QUOTE" button while the menu is open.

3. **BUG-003 Fix:** When the menu opens, insert a semi-transparent overlay `div` behind it (for example, a fixed-position element with `background: rgba(0, 0, 0, 0.5)`). This gives the menu visual prominence and also serves as a click target for dismissing the menu (fixing BUG-001 as well).

4. **BUG-004 Fix:** Change the menu dropdown from inline flow to `position: absolute` or `position: fixed`. This will make it float over the page content instead of pushing it down.

5. **BUG-005 Fix:** Add `padding-top` to the page body equal to the height of the fixed header bar. This ensures no content is hidden behind it on initial load.

6. **BUG-006 Fix:** Add `padding-right` or `margin-right` to the body text containers so that text does not extend behind the fixed sidebar button. Alternatively, reduce the width of the body content area.

7. **BUG-007 Fix:** Make the menu bar `position: sticky` with `top: 0` so it stays visible as the user scrolls down. Alternatively, move the hamburger icon into the fixed top header bar.

8. **BUG-008, BUG-009 Fix:** Update the Mumbai page template to use the correct city name ("Mumbai") in the hero image, headings, and footer address.

9. **BUG-010 Fix:** Rename the Mumbai page URL to `/packers-and-movers-mumbai.amp.html` to match the naming convention used by other city pages. Set up a 301 redirect from the old URL to avoid broken links.

---

*End of Report*
