# Design System: $RCPT — RECEIPT

## Product Identity

- **Product:** $RCPT, a memecoin narrative built around verifiable launch metrics.
- **Users:** Solana degenerates, early holders, screenshot-sharers, people tired of “trust me bro” launches.
- **Core action:** Check the receipt before aping.
- **Interface type:** Decide/Learn landing page with a Monitor-style receipt panel.
- **Visual direction:** brutalist audit slip — black, paper white, receipt red, stamped evidence.

## Surface Decision

This is a **Decide/Learn** surface: one idea lands per section and the hero is correct. The embedded receipt panel is a **Monitor** surface: dense, glanceable, data-first, no marketing fluff inside the panel. Do not turn the page into a generic three-feature-card SaaS grid.

## Color Tokens

- Background: `#08090B`
- Surface: `#111318`
- Surface raised: `#171A20`
- Border: `#2A2D33`
- Text primary: `#F2F0E9`
- Text secondary: `#9AA0A6`
- Accent / stamp: `#FF3B30`
- Success: `#4ADE80`
- Warning: `#FFB84F`
- Paper: `#F4F1E8`
- Paper ink: `#111111`

One primary accent only. Red means “receipt / evidence / contradiction”. Green means verified. Amber means pending.

## Typography

- Display: `Arial Narrow`, `Helvetica Neue`, sans-serif; 700–900 weight; tight tracking.
- Body: `Helvetica Neue`, Arial, sans-serif; 400/500.
- Data: `ui-monospace`, SFMono-Regular, Menlo, monospace; 500/700.
- Scale: 12, 14, 16, 20, 28, 40, 64, 96 px.
- Line heights: display 0.92, heading 1.05, body 1.55, data 1.3.

Avoid Inter-by-default. Use type scale and weight contrast before adding boxes.

## Spacing Scale

4, 8, 12, 16, 24, 32, 48, 64, 96 px.

## Layout

- Max width: 1200px.
- Grid: 12 columns desktop, 8 tablet, 4 mobile.
- Gutter: 24px desktop, 16px mobile.
- Breakpoints: 640px, 900px, 1200px.
- Hero: asymmetric 7/5 split, not centered.
- Receipt panel sits on the right as a physical object.

## Border Radius

- sm: 2px
- md: 4px
- lg: 8px
- full: 9999px

This brand is squared off. No pill-heavy cards.

## Surface Treatments

- Main cards: 1px border, flat surface, no shadow by default.
- Receipt slip: paper background, black ink, red stamp, subtle rotated paper edge via border only.
- Contrast panel: `#111318` with thin red top rule.
- No blur. No gradient. No glow.

## Component Conventions

- Buttons: primary solid red, secondary outline paper/white, disabled muted with `NOT LIVE` label.
- Status chips: monospace, uppercase, border 1px currentColor.
- Data rows: label left, value right, dotted leader or border-bottom.
- Stamp: rotated red bordered box with “RECEIPT” or “PENDING”.
- Ticker: horizontal marquee of real snapshot numbers, labelled as a dated snapshot.

## Interaction States

- Toggle: `PRE-LAUNCH` and `SAMPLE` in receipt panel.
- Pre-launch state: values show `PENDING`, stamp says `AWAITING LAUNCH`.
- Sample state: values show example data, watermark says `SAMPLE DATA — NOT LIVE`.
- Hover: border color moves to accent red, transform none.
- Focus: 2px red outline, 2px offset.
- Disabled CTA: no pointer, muted text, explanatory note.

## Animation Principles

- Fast: 150ms for hover/focus.
- Normal: 250ms for state toggles.
- Ticker: 28s linear loop, paused on hover and reduced motion.
- Only animate transform/opacity/border-color.
- `prefers-reduced-motion`: stop ticker, remove transitions.

## Content Blocks

1. Nav with wordmark and section links.
2. Hero: headline, subline, CTAs, receipt panel.
3. Ticker: real 99% club snapshots from 2026-11-27.
4. Problem: “WHAT THEY SAY” vs “WHAT THE RECEIPT SHOWS”.
5. Contradiction: DIH quote and 54.01% top-10 snapshot.
6. Ritual: 01 publish / 02 post / 03 check.
7. Launch promise checklist.
8. Final CTA: no contract yet, no presale, no wallet connection.
9. Footer with third-party verification links.

## Accessibility

- Semantic `nav`, `main`, `section`, `article`, `footer`.
- All interactive elements keyboard reachable.
- Focus rings visible on dark and paper surfaces.
- Contrast: white on black, black on paper, red used as accent not as sole information carrier.
- Data tables use real text, not images.
- Ticker duplicated content marked `aria-hidden` on the clone.

## Anti-Patterns to Avoid

- Generic AI SaaS cards with icons.
- Fake live metrics presented as real.
- Wallet connect buttons.
- Buy now buttons.
- Gradient glows, glassmorphism, rounded blob cards.
- Emoji mascots.
- “Guaranteed” or investment-return language.
- Unlabelled sample data.
