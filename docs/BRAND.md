# ROOM_404 Brand Guide

Use this guide for every page and component. Do not invent new colors.

![ROOM_404 logo](../assets/room404-logo.png)

![Brand color scheme, dark and light mode](../assets/brand-color-scheme.png)

Logo: red hat, neon red glow, black background, red eyes.

## Brand rule

Black more, red less. Red is for action and focus only: buttons, links, active states, highlights, and glow. Do not make the full page red. Dark mode is mostly black. Light mode is mostly white.

## Logo use

- Dark mode: use the logo as it is, on black.
- Light mode: put the logo inside a black circle or black rounded square so the glow and red eyes stay visible. Do not put the logo directly on white.
- Logo file: `assets/room404-logo.png`

## Dark mode colors

| Token | Hex | Use |
|---|---|---|
| Background | #050507 | Main page background |
| Surface | #0D0D12 | Card, navbar, popup |
| Surface muted | #17171F | Tag, toggle, input background |
| Border | #26262F | Card and divider border |
| Text | #F5F5F5 | Heading, main text |
| Muted text | #A1A1AA | Body text, caption |
| Primary | #FF1E2D | Button, link, active state, glow |
| Primary hover | #FF4D5E | Button hover, badge, highlight |
| Deep red | #8B000F | Gradient end, hat fill tone |
| Tint | #2A0206 | Section tint, badge background |
| On primary | #FFFFFF | Text on primary button |

## Light mode colors

Light mode red is slightly deeper so text and buttons stay readable on white.

| Token | Hex | Use |
|---|---|---|
| Background | #FAFAFA | Main page background |
| Surface | #FFFFFF | Card, navbar, popup |
| Surface muted | #F4F4F5 | Tag, toggle, input background |
| Border | #E4E4E7 | Card and divider border |
| Text | #09090B | Heading, main text |
| Muted text | #52525B | Body text, caption |
| Primary | #D90429 | Button, link, active state |
| Primary hover | #B00321 | Button hover |
| Tint | #FFF1F2 | Section tint, badge background |
| On primary | #FFFFFF | Text on primary button |

## Mode toggle

- Default: dark mode, it matches the logo.
- Toggle in navbar, user choice saved in browser.
- Respect system preference on first visit if the user has not chosen yet.

## CSS variables

Components must use these variables, never hard-coded colors, so one toggle switches the whole site.

```css
:root,
[data-theme="dark"] {
  --room-bg: #050507;
  --room-surface: #0D0D12;
  --room-surface-muted: #17171F;
  --room-border: #26262F;
  --room-text: #F5F5F5;
  --room-text-muted: #A1A1AA;
  --room-primary: #FF1E2D;
  --room-primary-hover: #FF4D5E;
  --room-primary-deep: #8B000F;
  --room-tint: #2A0206;
  --room-on-primary: #FFFFFF;
}

[data-theme="light"] {
  --room-bg: #FAFAFA;
  --room-surface: #FFFFFF;
  --room-surface-muted: #F4F4F5;
  --room-border: #E4E4E7;
  --room-text: #09090B;
  --room-text-muted: #52525B;
  --room-primary: #D90429;
  --room-primary-hover: #B00321;
  --room-primary-deep: #8B000F;
  --room-tint: #FFF1F2;
  --room-on-primary: #FFFFFF;
}
```
