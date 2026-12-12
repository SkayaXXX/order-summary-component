# Frontend Mentor - Order summary card solution

This is a solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover states for interactive elements

### Screenshot

![Order summary card desktop preview](./images/preview.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/SkayaXXX/order-summary-component)
- Live Site URL: [Live Demo](https://skayaxxx.github.io/order-summary-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- CSS Logical Properties

### What I learned

During this project, I focused on writing clean, semantic, and accessible HTML alongside modern CSS techniques. Key takeaways from this challenge include:

- Using semantic elements like `<article>` for self-contained components and `<button type="button">` for interactive UI actions instead of placeholder links.
- Applying CSS logical properties (`inline-size`, `margin-inline`, `margin-block-start`) to create adaptable layouts.
- Structuring responsive styles with a mobile-first workflow and clean CSS custom properties for colors, shadows, and border radii.
- Managing interactive states (`:hover` and `:focus-visible`) to ensure keyboard accessibility.

```css
.summary-card {
  max-inline-size: min(100%, 20.4375rem);
  background-color: var(--color-white);
  border-radius: var(--radius-card);
  overflow: hidden;
  box-shadow: var(--shadow-card);
  margin-inline: auto;
}
```

### Continued development

In future projects, I plan to continue improving my responsive layout skills, explore CSS Grid for more complex component structures, and start adding interactive JavaScript functionality to make components dynamic.

## Author

- Frontend Mentor - [@SkayaXXX](https://frontendmentor.io/profile/SkayaXXX)
- GitHub - [@SkayaXXX](https://github.com/SkayaXXX)
