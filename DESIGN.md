---
name: George Shaheen Directory
description: Authentic 1996 Apache Index of / early-web raw HTML personal directory
colors:
  bg: "#ffffff"
  ink: "#000000"
  link: "#0000ee"
  link-visited: "#551a8b"
  link-active: "#cc0000"
typography:
  headline:
    fontFamily: "'Times New Roman', Times, serif"
    fontSize: "clamp(1.5rem, 1.35rem + 0.75vw, 1.75rem)"
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: "'Times New Roman', Times, serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  mono:
    fontFamily: "'Courier New', Courier, monospace"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.75
  mono-compact:
    fontFamily: "'Courier New', Courier, monospace"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "'Times New Roman', Times, serif"
    fontSize: "0.9rem"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  none: "0px"
spacing:
  page-y: "1.5rem"
  page-x: "2rem"
  page-mobile-y: "1.25rem"
  page-mobile-x: "1rem"
  name-col: "21ch"
  heading-gap: "1rem"
  rule-y: "0.45rem"
  row-py: "0.25rem"
  row-mobile-gap: "0.15rem"
  row-mobile-my: "0.9rem"
  row-touch-my: "1.15rem"
  footer-top: "0.9rem"
  touch-min: "2.75rem"
  focus-offset: "2px"
components:
  directory-heading:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    typography: "{typography.headline}"
    rounded: "{rounded.none}"
  directory-header:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
  directory-rule:
    rounded: "{rounded.none}"
    width: "100%"
  directory-nav:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: "0"
  directory-row:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: "0.25rem 0"
  directory-link:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.link}"
    typography: "{typography.mono}"
    rounded: "{rounded.none}"
    padding: "0"
  directory-link-visited:
    textColor: "{colors.link-visited}"
  directory-link-active:
    textColor: "{colors.link-active}"
  directory-link-touch:
    textColor: "{colors.link}"
    typography: "{typography.mono}"
    height: "{spacing.touch-min}"
    padding: "0"
  footer-address:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
  directory-favicon:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    size: "16px"
---

# Design System: George Shaheen Directory

## Overview

**Creative North Star: "The 1996 Server Index"**

This design system treats the personal web page as a raw, honest 1996 Apache `Index of /` server directory rather than a modern marketing card or portfolio showcase. Every visual decision flows from classic browser document defaults: an unbroken pure-white canvas, high-contrast black ink, native Times serif framing around a fixed-width Courier tabular listing, unstyled native horizontal rules, and immediately legible unvisited, visited, and active hyperlinks.

Beneath that austere 1996 exterior sits quiet modern resilience. CSS Grid replaces fragile `<pre>` whitespace padding so columns align cleanly on desktop and stack without awkward breaks down to 320px viewports, semantic HTML5 landmarks and screen-reader-only external-link notices preserve assistive clarity, coarse-pointer devices expand link hits to 44px, and Forced Colors Mode honors system focus highlights. The system deliberately refuses web fonts, JavaScript, cards, floating windows, shadows, animations, portraits, bios, and decorative CSS.

**Key Characteristics:**
- Unadorned single-mode light document (`#ffffff` ground, `#000000` ink, `color-scheme: light`) with zero surfaces, cards, or decorative chrome.
- Native system typography pairing bold and italic Times serif framing (`<h1>`, `<address>`) with fixed-width Courier monospace columns (`Name`, `Location`, destination links, and plaintext `https://` URLs).
- Classic early-browser hyperlink state triad (`#0000ee` link, `#551a8b` visited, `#cc0000` active) with persistent underlines and crisp square `:focus-visible` outlines.
- Zero-dependency static delivery: zero external fonts, zero JavaScript, zero CSS animations, and a 16×16 crisp-edged monochrome directory SVG favicon.
- Modern structural accessibility underneath early-web presentation: `21ch` grid column alignment, `< 32rem` stacked mobile reflow with `<wbr>` slash breaks, and `2.75rem` coarse-pointer touch targets.

## Colors

A strict five-color early-browser palette grounded in pure white and pure black with traditional hyperlink state semantics and zero intermediate grey tones.

### Primary
- **Classic Hyperlink Blue** (`#0000ee`, 9.40:1 on white): Unvisited directory links (`:link`), text selection highlight background (`::selection`), keyboard `:focus-visible` outline, and the three horizontal directory index bars inside the 16×16 SVG favicon.

### Secondary
- **Visited Plum** (`#551a8b`, 11.01:1 on white): Browser-standard `:visited` hyperlink state so returning visitors can immediately distinguish destinations already opened.

### Tertiary
- **Active Crimson** (`#cc0000`, 5.89:1 on white): Pressed `:active` hyperlink state, set slightly deeper than `#ff0000` to clear WCAG AA contrast while preserving the classic early-browser click flash.

### Neutral
- **Document White** (`#ffffff`, `color-scheme: light`, browser `theme-color`): Unbroken root document canvas, selected-text foreground (`::selection`), and favicon background.
- **Document Black** (`#000000`, 21.00:1 on white): Primary text across the `<h1>` heading, `Name` and `Location` column headers, plaintext `https://` URLs, italic `<address>` footer, and monochrome folder outline in the favicon.

Under `@media (forced-colors: active)`, keyboard focus outlines defer from Classic Hyperlink Blue to the operating system `Highlight` system color keyword.

### Named Rules
**The Five-Color Browser Contract Rule.** Every authored pixel across the document and favicon comes strictly from five early-browser colors (`#ffffff`, `#000000`, `#0000ee`, `#551a8b`, `#cc0000`), with zero custom greys, tinted fills, or hover washes.

**The Honored Link-State Rule.** Hyperlinks maintain distinct unvisited (`#0000ee`), visited (`#551a8b`), and active (`#cc0000`) ink with persistent underlines rather than collapsing visited links back into primary blue or removing underlines at rest.

## Typography

**Headline & Body Font:** `'Times New Roman', Times, serif` (native browser serif; zero external web fonts)
**Listing / Mono Font:** `'Courier New', Courier, monospace` (native browser monospace; zero external web fonts)

**Character:** Pure early-HTML editorial utility—Times serif frames the document header and server signature while fixed-width Courier renders the tabular directory entries with crisp character-grid alignment.

### Hierarchy
- **Headline** (`700`, `clamp(1.5rem, 1.35rem + 0.75vw, 1.75rem)`, line-height `1.25`): Flush-left directory title (`Index of /georgeshaheen`) in bold Times serif with `1rem` bottom spacing.
- **Body** (`400`, `1rem`, line-height `1.5`): Document root Times serif baseline inherited across non-tabular content.
- **Mono** (`400`, `0.9375rem`, line-height `1.75`): Fixed-width Courier listing for the `Name` / `Location` header and desktop directory entries; interactive links tighten line-height to `1.25` with a `2px` underline offset.
- **Mono Compact** (`400`, `0.875rem`, line-height `1.45`): Secondary URL line when directory rows stack on mobile viewports (`max-width: 32rem`), paired with `overflow-wrap: break-word` and `<wbr>` slash breakpoints.
- **Label** (`400`, italic, `0.9rem`, line-height `1.5`): Italic Times serif `<address>` colophon (`georgeshaheen.com`) positioned `0.9rem` below the closing horizontal rule.

### Named Rules
**The Zero-Webfont Rule.** All typography resolves strictly to native `'Times New Roman', Times, serif` and `'Courier New', Courier, monospace` system font stacks; external font stylesheets and font files are never loaded.

**The Serif-Frame, Mono-Index Rule.** Document framing (`<h1>` title and `<address>` signature) stays in Times serif while tabular directory metadata (`Name`, `Location`, destination links, and `https://` URLs) stays in Courier monospace.

## Layout

The page flows flush-left across the full browser viewport without centered card wrappers or artificial max-width boxes, using classic browser document margins (`1.5rem` vertical, `2rem` horizontal on desktop; tightening to `1.25rem` vertical, `1rem` horizontal below `32rem` / `512px`).

Tabular precision comes from a shared two-column CSS Grid (`21ch minmax(0, 1fr)`, baseline-aligned) applied identically to the `Name` / `Location` column header and every directory row. Vertical cadence stays tight and factual: `1rem` beneath the `<h1>`, `0.45rem` vertical margin around each native `<hr>`, `0.25rem` vertical padding per desktop directory row, and `0.9rem` top clearance before the `<address>` footer.

At `max-width: 32rem` (`512px`), the column header switches to block display and hides the `Location` label while each directory row stacks into a single `1fr` column (`0.15rem` row gap, `0.9rem` vertical row margin) so the link sits directly above its compact `0.875rem` URL with `<wbr>` slash break hints. On coarse-pointer devices (`@media (pointer: coarse)`), hyperlinks expand to `inline-flex` with `2.75rem` (`44px`) minimum block height; when both `max-width: 32rem` and `pointer: coarse` apply, row gap collapses to `0` and vertical row margin widens to `1.15rem` to keep touch targets well separated.

### Named Rules
**The 21-Character Column Rule.** Desktop column headers and directory rows share a single `21ch minmax(0, 1fr)` grid track so destination URLs align along one fixed character vertical without fragile `<pre>` whitespace padding.

## Elevation & Depth

This system is strictly flat on a single pure-white document plane (`#ffffff`). It uses zero `box-shadow`, zero `backdrop-filter`, zero tonal surface containers, and zero animated transitions or hover lifts. The only trace of relief anywhere on the page is the browser's unstyled native `<hr>` inset groove, preserving authentic 1996 user-agent rendering without custom CSS elevation.

### Named Rules
**The Zero-Elevation Document Rule.** Content rests on one flat white plane (`#ffffff`) with zero shadows, gradients, cards, or motion; visual separation is handled exclusively by typography, grid alignment, and native horizontal rules.

## Shapes

All geometry is unrounded and square (`0px` corner radius everywhere). Links carry crisp rectangular `2px solid` focus outlines offset by `2px`, native horizontal rules span full document width with square edges, and screen-reader-only helper text uses `clip-path: inset(50%)` solely for accessibility hiding rather than visual styling.

The 16×16 SVG favicon extends the same sharp rectilinear grammar onto an integer pixel grid (`shape-rendering="crispEdges"`), constructing a monochrome `#000000` folder outline and three `#0000ee` horizontal directory bars on `#ffffff` with zero anti-aliased curves.

### Named Rules
**The Crisp-Edge Square Rule.** Every box, focus outline, horizontal divider, and 16×16 SVG grid primitive stays strictly square (`0px` radius) with no rounded pills, soft corners, or organic curves.

## Components

Every component is an honest, minimal HTML element styled with lightweight native CSS—zero cards, zero buttons, zero inputs, and zero decorative wrappers.

### Directory Heading
Flush-left document title announcing the Apache directory path (`Index of /georgeshaheen`).
- **Typography:** Bold Times serif (`700`, `clamp(1.5rem, 1.35rem + 0.75vw, 1.75rem)`, line-height `1.25`).
- **Color & Spacing:** Document Black (`#000000`) directly on Document White (`#ffffff`), zero top/side margins and `1rem` bottom clearance.

### Directory Column Header
Monospace column labels (`Name` and `Location`) mirrored directly above the opening horizontal rule.
- **Layout:** Two-column `21ch minmax(0, 1fr)` grid (`aria-hidden="true"`, zero margin) in `0.9375rem` Courier monospace (`line-height: 1.75`).
- **Mobile Behavior:** Below `32rem` (`512px`), collapses to block layout and hides `Location` so `Name` introduces the stacked list cleanly.

### Native Horizontal Rule
Unstyled browser-native `<hr>` dividers framing the top and bottom of the directory listing.
- **Geometry:** Full-width square native inset rule (`width: 100%`, `0px` radius) with `0.45rem` top and bottom margin and zero custom border or color overrides.

### Navigation
Semantic `<nav aria-label="Directory">` wrapping a list-reset `<ul role="list">` of external directory rows.
- **Row Layout:** Each row uses a baseline-aligned `21ch minmax(0, 1fr)` grid with `0.25rem` vertical padding on desktop, pairing the destination hyperlink in column one with its exact plaintext `https://` URL (`overflow-wrap: break-word` plus `<wbr>` slash breakpoints) in column two.
- **Responsive Reflow:** Below `32rem`, rows stack to a single `1fr` column (`0.15rem` row gap, `0.9rem` vertical margin; `0` row gap and `1.15rem` vertical margin on coarse touch screens) with the URL stepping down to `0.875rem` (`line-height: 1.45`).

### Directory Hyperlink
Authentic underlined monospace destination link preserving classic browser state cues and modern accessibility.
- **Resting & State Colors:** Unvisited `#0000ee` (`:link`), visited `#551a8b` (`:visited`), active `#cc0000` (`:active`), with persistent underline (`text-underline-offset: 2px`), `line-height: 1.25`, and `justify-self: start`.
- **Selection & Focus:** Text selection inverts to `#0000ee` background with `#ffffff` ink (`::selection`); keyboard focus draws a crisp square `2px solid #0000ee` outline offset by `2px` (automatically switching to system `Highlight` under `@media (forced-colors: active)`).
- **Touch & Screen-Reader Ergonomics:** Expands to `inline-flex` centered vertically at `min-block-size: 2.75rem` (`44px`) on `@media (pointer: coarse)` devices, opens external targets with `rel="noopener noreferrer"`, and appends a visually hidden `(opens in new tab)` notice.

### Footer Signature
Unobtrusive `<footer>` server signature echoing Apache's auto-index colophon (`<address>georgeshaheen.com</address>`).
- **Typography & Spacing:** Italic Times serif (`400`, `0.9rem`, line-height `1.5`) in `#000000`, placed `0.9rem` below the closing `<hr>`.

### Monochrome Directory Favicon
Crisp pixel-grid SVG directory icon (`favicon.svg`) matching the exact three-color document palette.
- **Geometry & Colors:** `16×16` integer `viewBox` with `shape-rendering="crispEdges"`, `#ffffff` ground, 1px `#000000` folder perimeter, and three `#0000ee` horizontal index lines inside the folder body.

## Do's and Don'ts

### Do:
- **Do** keep the page on a single pure-white (`#ffffff`) light-mode browser canvas (`color-scheme: light`) with `#000000` ink and zero decorative containers.
- **Do** pair native `'Times New Roman', Times, serif` for document framing (`<h1>`, `<address>`) with native `'Courier New', Courier, monospace` for column headers, links, and plaintext URLs, loading zero external fonts.
- **Do** preserve all three classic browser hyperlink states (`#0000ee` unvisited, `#551a8b` visited, `#cc0000` active) with persistent underlines (`text-underline-offset: 2px`) and square `2px solid` `:focus-visible` outlines (`Highlight` in Forced Colors Mode).
- **Do** align desktop column headers and directory rows on the shared `21ch minmax(0, 1fr)` grid and stack cleanly to one column below `32rem` (`512px`) with `<wbr>` slash breaks and `2.75rem` (`44px`) coarse-pointer touch targets.
- **Do** frame the directory list with unstyled native `<hr>` rules (`0.45rem` vertical margin) and screen-reader-only `(opens in new tab)` announcements on external links.

### Don't:
- **Don't** introduce web fonts, JavaScript, CSS animations, hover transitions, shadows, gradients, or rounded corners (`border-radius` remains `0px`).
- **Don't** wrap directory entries in cards, floating windows, tinted hover rows, chips, or icon-prefixed button pills.
- **Don't** remove link underlines at rest or collapse `:visited` (`#551a8b`) and `:active` (`#cc0000`) link states back into `#0000ee`.
- **Don't** add biographical prose, project blurbs, portraits, or decorative chrome outside the `Index of /` heading, column header, link/URL rows, native `<hr>` rules, and `<address>` footer.
- **Don't** center the document in a narrow card wrapper or replace CSS Grid column alignment with literal `<pre>` whitespace padding that breaks mobile viewports below `32rem`.
