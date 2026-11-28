---
name: George Shaheen Lyrical Specimen Portfolio
description: Gracious, swooping, minimally whimsical single-mode personal portfolio on ultra light paper grey
colors:
  bg: "#f4f4f5"
  ink: "#141518"
  ink-muted: "#52535a"
  rule: "rgba(20, 21, 24, 0.13)"
  rule-strong: "rgba(20, 21, 24, 0.28)"
  accent: "#1d4ed8"
  accent-dot: "#2563eb"
typography:
  root:
    fontSize: "16px"
  display:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "clamp(2.25rem, 5.4vw, 2.95rem)"
    fontWeight: 300
    lineHeight: 1.04
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Spectral, Georgia, 'Times New Roman', serif"
    fontSize: "1.55rem"
    fontWeight: 300
    lineHeight: 1.12
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Sora, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
    fontSize: "0.94rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "normal"
  mono:
    fontFamily: "JetBrains Mono, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "0.84rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  mono-sm:
    fontFamily: "JetBrains Mono, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "0.8125rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "normal"
  mono-xs:
    fontFamily: "JetBrains Mono, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "0.74rem"
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: "0.03em"
spacing:
  page-max: "700px"
  row-py: "1.85rem"
  action-gap: "1.5rem"
  touch-min: "44px"
---

## Overview

A gracious, swooping, minimally whimsical personal portfolio for George Shaheen on a single-mode ultra light grey paper ground (`#f4f4f5`). Pairs light calligraphic `Spectral` serif typography (mixing upright and italic poise) with `Sora` descriptions, `JetBrains Mono` metadata, tapered ink hairlines, a single swooping calligraphic SVG divider, an interactive gossamer silk-thread `<canvas>`, and a razor-sharp cropped pixel-art portrait (`gshaheen_sprite.png`) that hops gently and plucks the silk threads on click.

## Colors

- **Paper Ground**: Single mode `#f4f4f5`.
- **Primary Ink**: Deep charcoal `#141518` (>16:1 contrast against ground).
- **Muted Slate**: `#52535a` for descriptions, domain tags, and colophon (~7.0:1 contrast).
- **Tapered Hairlines**: `rgba(20, 21, 24, 0.13)` fading softly to transparent at both ends; `rgba(20, 21, 24, 0.28)` for resting link underlines and the swooping header arc.
- **Cobalt Accent**: `#1d4ed8` hover/focus ink, swoop-rule inflection dot, four-point spark SVG, and central silk filament; `#2563eb` dotted shimmer underline (~6.5:1 contrast).

## Typography

- **Name / Display**: `Spectral` light (`300`), `clamp(2.25rem, 5.4vw, 2.95rem)`, with `shaheen` set in italic for lyrical contrast.
- **Project Titles**: `Spectral` light (`300`), `1.55rem`, clickable links that glide `+4px` into italic cobalt with an emerging 9×9 four-point star SVG on hover/focus.
- **Descriptions**: `Sora` regular (`0.94rem`, line height `1.65`, `52ch` measure, natural sentence case).
- **Metadata & Actions**: `JetBrains Mono` with `tabular-nums`.

## Components & Signature Interactions

- **Swooping Silk Thread Canvas (`#ribbon-canvas`)**: Three gossamer quadratic-Bezier filaments arcing diagonally across `#f4f4f5` (two translucent graphite, one whisper-soft cobalt). Bends gently toward desktop pointer movement with damped spring physics, ripples when the pixel sprite is tapped, settles to stillness (`cancelAnimationFrame`) when idle, pauses on `document.hidden`, and disables completely under `prefers-reduced-motion: reduce`.
- **Swooping Header Divider (`.swoop-rule`)**: Single `non-scaling-stroke` calligraphic SVG arc with a tiny cobalt inflection dot separating header and projects.
- **Interactive Pixel Seal (`gshaheen_sprite.png`)**: Tightly cropped `144×280` sprite rendered at `36×70` CSS px (`image-rendering: pixelated`) inside a ≥44px `<button>` that performs a gentle elastic hop and plucks the background silk threads when clicked.
- **Interactive Links**: Minimum `44px` touch target height, authored 10×10 SVG external-arrow indicators, project-scoped `aria-label`s noting `(opens in new tab)`, full `:focus-visible` and `:active` parity, and crisp transparent-backed cobalt dotted shimmer on hover/focus.
