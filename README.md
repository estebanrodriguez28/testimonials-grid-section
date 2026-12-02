# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### Screenshot

![](./images/project-screenshot.png)

### Links

- [GitHub URL](https://github.com/estebanrodriguez28/testimonials-grid-section)
- [Live Site URL](https://estebanrodriguez28.github.io/testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- CSS Grid
- Mobile-first workflow
- SCSS

### What I learned

On November 28th I predicted the project would take around 5 hours, spread over 2 days with a due date of December 1st. As of today, December 1st, the project took 5 and a half hours.

---

I used grid for the top of the card with the profile image, name, and verification label. Initially I had set a `max-width` to the grid container, then created 2 columns with `fr` to distribute the space. This caused the image's column to be much wider than the design as the image's column was taking up half of the remaining space.

The `auto` keyword allows you to make a column as large as it's content, which was perfect to make the first column as wide as the image, then set the second column to `fr` to take up the remaining space:

```scss
// scss/components/_card.scss
.card {
  &__header {
    display: grid;

    grid-template-columns: auto 1fr;
    grid-template-areas:
      "image name"
      "image verify";

    column-gap: 15px;
  }

  &__graduate-picture {
    grid-area: image;
    border-radius: 50%;
    width: 30px;
    align-self: center;
  }

  &__graduate-name {
    grid-area: name;
    font-size: inherit;
    //move the persons name closer to text below
    align-self: end;
  }

  &__graduate-verification {
    grid-area: verify;
    font-size: 0.688rem;
    opacity: 0.8;
  }
}
```

You could also use `min-content` which makes the width of a column the smallest possible size. For text, the column will wrap the text at every chance so the text will be multiple lines. Setting the column to `min-content` for the first column would work to make that column the same size as the image. However in my css reset I set `max-width: 100%` for all images.

Meaning if `min-content` was set for the image column, the column would be 0 because the img size is set with a percentage and the image's smallest possible size is 0 (parent container could be 0). I felt like `max-width: 100%` is a reasonable reset to prevent image's from overflowing their parent container so I went with `auto` for the column instead.

> [!NOTE]  
> Use the `auto` keyword to create columns in css grid that fit their content and can also stretch to take up the extra space. Use the `min-content` keyword to create columns that fit the smallest possible size of the content and cannot stretch.

---

Initially, I set the class name for positioning the reviews in the grid with numbers `card--review-3` but as I was trying to see which number belonged to which person I realized I needed better class names. I asked Claude and suggested to use the person's name for the class that place them in the grid.

```scss
// scss/layout/_grid.scss
@media screen and (min-width: $large-desktop-breakpoint) {
  .card-grid {
    padding: 0 2rem;
    max-width: 80rem;
    grid-template-columns: repeat(4, 1fr);
    grid-template-areas:
      "daniel daniel jonathan kira"
      "jeanette patrick patrick kira";
  }
}
```

```scss
// scss/components/_card.scss
@media screen and (min-width: $large-desktop-breakpoint) {
  .card {
    &--daniel {
      grid-area: daniel;
    }

    &--jonathan {
      grid-area: jonathan;
    }

    &--kira {
      grid-area: kira;
    }

    &--jeanette {
      grid-area: jeanette;
    }
    &--patrick {
      grid-area: patrick;
    }
  }
}
```

By using the person's name for classes, I was more easily able to know which card I was working on.

> [!NOTE]  
> Create meaningful relevant classnames, like a person's name, to make your job easier

---

Classes in BEM can have more than one modifier class, for the `.card` class there is the modifier class for positioning card in the grid with the person's name `.card--daniel` and another modifier class for changing the `background-color` and `color`. This way, we can split classes based on separate concerns, layout vs color.

```html
<article class="card card--jonathan card--grey-white-txt"></article>
```

```scss
.card {
  &--grey-white-txt {
    background-color: $grey-500;
    color: $white;
  }
}
```

---

Initially, I had `<h1>` tags for every person's name in the card but that's not best practice, a page should have just one `<h1>` tag that describes the content. But the design did not have any title, there's just the grid.

What you can do is have an `<h1>` tag then create a class that hides the tag visually while still being able to be picked up by screen readers and give a description of the page.

```html
<h1 class="sr-only">Grid of cards with reviews for a programming bootcamp</h1>
```

---

For decorative images, you can use `background-image` and `background-position` in css to place the image. Plus putting the image within the media query makes the quotes image only show up on desktop, not mobile like the design.

```scss
@media screen and (min-width: $large-desktop-breakpoint) {
  .card {
    &--quote-img {
      background-image: url("/testimonials-grid-section/images/bg-pattern-quotation.svg");
      background-repeat: no-repeat;
      background-position: 85% 10%;
    }
  }
}
```

---

The `<blockquote>` tag shows you are quoting from another source, more semantic for the card than the `<p>` tag I had before as we are quoting other people's reviews.

```html
<blockquote class="card__text">
  <!-- Review Text -->
</blockquote>
```

### Continued development

I want to continue writing better css with BEM, creating more maintainable css with meaningful classnames and to create more regular commits throughout my project.

### Useful resources

- [Auto Keyword CSS Grid](https://www.joomlashack.com/blog/tutorials/auto-keyword-and-repeat-notation/) - This article helped explained the auto keyword for css grid in a clear way.
- [Min-content Keyowrd](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/min-content) - This MDN article helped explain the min-content keyword.

### AI Collaboration

I used Claude to review my project and have me suggestions for improvements such as using only h1 tag, better class names for card modifiers (naming based on person's name instead of random numbers), pointing me toward more semantic html such as `<blockquotes>`.

I also used Claude code to make small isolated changes such as changing all `<p>` tags with the quoted review to `<blockquotes>`. Or taking the colors in the style guide and turing them to scss vairables. Manual and tedious tasks are what I explicitly tell Claude to change in my project.

## Author

- Frontend Mentor - [@estebanrodriguez28](https://www.frontendmentor.io/profile/estebanrodriguez28)
