# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive blog preview card: an illustration, category tag, publish date, linked article title, excerpt and author. It scales from 320px phones to desktop, and its title link responds to both mouse hover and keyboard focus.

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Blog preview card at desktop width on a yellow background](./screenshot.png)

### Links

- Solution URL: [Frontend Mentor solution](https://www.frontendmentor.io/solutions/blog-preview-card-with-semantic-html-variable-font-and-figma-tokens-CKhLVnl3hu)
- Repository: [GitHub](https://github.com/Avi-E-Koenig/blog-preview-card)
- Live Site URL: [avi-e-koenig.github.io/blog-preview-card](https://avi-e-koenig.github.io/blog-preview-card/)

## My process

Values come from the Figma file (colors, four text presets, spacing, radii, the hard offset shadow and the hover state). I verified the build by measuring the rendered card against the Figma frames: 384×522 on desktop and 327×501 on mobile.

### Built with

- Semantic HTML5 markup (`article`, `h1` link, `time`, author `footer`)
- CSS custom properties mirroring the Figma tokens
- CSS Grid
- Mobile-first type scale switched with a single media query
- Self-hosted variable font (`@font-face` with a weight range)

### What I learned

**A variable font needs one `@font-face`, not one per weight.** Declaring the weight range lets a single file serve both 500 and 800:

```css
@font-face {
  font-family: "Figtree";
  src: url("../assets/fonts/Figtree-VariableFont_wght.ttf") format("truetype");
  font-weight: 300 900;
}
```

**Responsive type by swapping tokens, not rules.** The mobile and desktop designs use different text sizes. Instead of overriding each selector, the media query only redefines the custom properties:

```css
@media (min-width: 30em) {
  :root {
    --fs-title: 1.5rem;
    --fs-body: 1rem;
    --fs-small: 0.875rem;
  }
}
```

**Semantic date.** `<time datetime="2023-12-21">` gives machines an unambiguous date while people still read "21 Dec 2023".

### What tripped me up

**The card came out 2px larger than the design.** My first build measured 384×524 with a 334px-wide image, against 384×522 and 336px in Figma. The cause: Figma draws the card's 1px stroke _inside_ the frame, while a CSS `border` sits _outside_ the padding. Subtracting the border from the padding made the content box match exactly:

```css
padding: calc(var(--space-200) - var(--border-card));
```

**Hover contrast.** The design's yellow hover color has a 1.5:1 contrast ratio on the white card. I kept it because it is a transient state and part of the brief. For keyboard users, focus gets the same color change **plus** a 2px dark outline, so the focused element is always clearly visible.

### Continued development

- Decide when a whole card should be clickable (a "stretched link" with `::after`) versus only the title, and how each affects screen-reader output.
- Fluid type with `clamp()` instead of a single breakpoint, once designs give more than two sizes.

### Useful resources

- [MDN – Variable fonts guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_fonts/Variable_fonts_guide) - Weight ranges in `@font-face`.
- [MDN – `:focus-visible`](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Showing focus rings for keyboard users without affecting mouse clicks.

### AI Collaboration

I used [Claude Code](https://claude.com/claude-code) as a pair programmer:

- I directed the structure and reviewed the result; Claude drafted the markup and CSS, pulled exact values from the Figma file, and ran the checks.
- Verification was tool-driven: computed-geometry comparison against the Figma frames, screenshots at 1440/375/320px, automated hover and keyboard-focus checks, and WCAG contrast calculations.
- The geometry comparison caught the 2px stroke difference described above, which would have been hard to see in a screenshot.

## Author

- Frontend Mentor - [@Avi-E-Koenig](https://www.frontendmentor.io/profile/Avi-E-Koenig)
- GitHub - [@Avi-E-Koenig](https://github.com/Avi-E-Koenig)
