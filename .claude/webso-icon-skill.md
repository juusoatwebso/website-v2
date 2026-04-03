---
name: webso-icon
description: Create branded animated SVG illustrations for the Webso website
user_invocable: true
---

# Webso Animated Illustration Generator

Create animated SVG illustrations as React components using Framer Motion for the Webso website.

## Design Principles

Each illustration should be **conceptually unique** — not generic cubes. The shape language should communicate the concept:
- **Pipeline/process** → horizontal flow with stages
- **Quality/talent** → rising bar chart, signal strength
- **Partnership** → overlapping frames, shared zone
- **Tech stack** → horizontal layers stacked vertically
- **Network/AI** → graph nodes connected by edges
- **Data** → grid of dots or small rectangles
- **Security** → nested frames, lock shape
- **Speed** → angled lines, motion streaks

## Visual Rules

1. **Hard corners only**: No `rx`, no rounded. `strokeLinecap="square"`, `strokeLinejoin="miter"`.
2. **Dashed wireframes**: `strokeDasharray="2 2"`, white at 0.15–0.28 opacity, `strokeWidth="0.75"`.
3. **ONE blue accent element max**: `#1560D4`. The most important element in the illustration. Other elements are white at moderate opacity (visible but not dominant).
4. **White + blue combo**: Inside the accent element, add white inner lines/details (e.g. cross, inner text lines) at 0.3–0.5 opacity. This creates a white-on-blue contrast that makes the accent pop.
5. **Corner tick marks**: Small 5px lines extending from key corners (matching site's corner-brackets motif). On all primary elements.
6. **Colors only**: `rgba(255,255,255, 0.08–0.35)` for structure, `#1560D4` and `rgba(21,96,212, 0.15–0.3)` for accent fill.
6. **Background**: transparent (sits on `#06080F`).
7. **ViewBox**: `0 0 200 140` standard.

## Animation Rules (Framer Motion)

- Elements fade in staggered on scroll: `initial={{ opacity: 0 }}`, `whileInView={{ opacity: 1 }}`, `viewport={{ once: true }}`
- Accent element has a slow breathing pulse: `animate={{ opacity: [0, 0.12, 0] }}`, duration 3-5s, repeat Infinity
- Optional: one small data pulse (3×2 rect) moving along a connection line
- Connection lines draw themselves: `initial={{ pathLength: 0 }}`, `whileInView={{ pathLength: 1 }}`
- Keep animations subtle. No bouncing, no spinning, no scaling.

## Component Template

```tsx
"use client";
import { motion } from "framer-motion";

export function IconName({ className = "" }: { className?: string }) {
  return (
    <div className={className}>
      <svg viewBox="0 0 200 140" fill="none" className="w-full">
        {/* 1. Dashed wireframe structure */}
        {/* 2. Connection lines (dashed, draw on scroll) */}
        {/* 3. Optional data pulse */}
        {/* 4. The ONE blue accent element */}
        {/* 5. Blue breathing overlay */}
        {/* 6. Corner tick marks on key elements */}
      </svg>
    </div>
  );
}
```

## File Location

`/src/components/illustrations/`

## Existing Illustrations (reference for consistency)

- `ProcessIllustration.tsx` — Pipeline: code input → processor (blue diamond) → deploy output
- `TalentIllustration.tsx` — Rising bar chart, tallest bar is blue
- `PartnerIllustration.tsx` — Two overlapping rectangles, blue overlap zone
- `CodeStackIllustration.tsx` — Horizontal layers stacked, one blue layer (AI)
- `AINetworkIllustration.tsx` — Graph with nodes and edges, center node blue
