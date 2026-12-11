# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Desktop screenshot of the testimonials grid](./screenshot.png)

### Links

- Solution URL: [GitHub repository](https://github.com/samarthvarpe515/Testimonials-grid-section)
- Live Site URL: [Live site](https://samarthvarpe515.github.io/Testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup (`main`, `article`, `header`, `blockquote`)
- CSS custom properties
- CSS Grid with `grid-template-areas`
- Flexbox
- Mobile-first workflow

### What I learned

The desktop layout comes from named grid areas. That made the five-card layout easy to read in the CSS and easy to change at each breakpoint:

```css
.testimonials {
  grid-template-columns: repeat(4, 1fr);
  grid-template-areas:
    "daniel   daniel  jonathan kira"
    "jeanette patrick patrick  kira";
}
```

I also placed the decorative quotation mark on Daniel's card with a `::after` pseudo-element and `isolation: isolate`. That keeps it behind the text without an extra `<img>` in the HTML.

The layout has three stages:

- **Mobile:** a single column
- **Tablet:** two columns, with Daniel's and Patrick's cards spanning both
- **Desktop:** the full four-column grid

### Continued development

- Comparing `grid-template-areas` with explicit row and column spans on larger, more dynamic layouts
- Testing more carefully across the full 320px to wide-screen range

### AI Collaboration

I used Dia, an AI browser assistant, to generate the HTML and CSS and to guide me through uploading the project to GitHub and setting up GitHub Pages. I checked the result against the design files and reviewed the code to understand the grid approach.

## Author

- GitHub - [@samarthvarpe515](https://github.com/samarthvarpe515)
- Frontend Mentor - [@samarthvarpe515](https://www.frontendmentor.io/profile/samarthvarpe515)
