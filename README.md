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
- [Acknowledgments](#acknowledgments)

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

You could also use `min-content` which makes the width of a column the smallest possible size. For text, column will wrap the text at every chance so text will be multiple lines. Setting the column to `min-content` for the first column would work to make that column the same size as the image. However in my css reset I set `max-width: 100%` for all images.

Meaning if `min-content` was set for the image, it's column would be 0 because the img size is set with a percentage and the image's smallest possible size is 0. I felt like `max-width: 100%` is a reasonable reset to prevent image's from overflowing their parent container so I went with `auto` for the column instead.

> [!NOTE]  
> Use the `auto` keyword to create columns in css grid that fit their content.

Initially, I set the class name for positioning the reviews in the grid with numbers `card--review-3` but as I was trying to see which number belonged to which person I saw how there must be a better class name. I asked Claude and suggested to use the person's name for the class that place them in the grid.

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
> Create classes that are easily understandable by attatching meaning

```html
<h1>Some HTML code I'm proud of</h1>
```

```css
.proud-of-this-css {
  color: papayawhip;
}
```

```js
const proudOfThisFunc = () => {
  console.log("🎉");
};
```

If you want more help with writing markdown, we'd recommend checking out [The Markdown Guide](https://www.markdownguide.org/) to learn more.

**Note: Delete this note and the content within this section and replace with your own learnings.**

### Continued development

Use this section to outline areas that you want to continue focusing on in future projects. These could be concepts you're still not completely comfortable with or techniques you found useful that you want to refine and perfect.

**Note: Delete this note and the content within this section and replace with your own plans for continued development.**

### Useful resources

- [Example resource 1](https://www.example.com) - This helped me for XYZ reason. I really liked this pattern and will use it going forward.
- [Example resource 2](https://www.example.com) - This is an amazing article which helped me finally understand XYZ. I'd recommend it to anyone still learning this concept.

**Note: Delete this note and replace the list above with resources that helped you during the challenge. These could come in handy for anyone viewing your solution or for yourself when you look back on this project in the future.**

### AI Collaboration

Describe how you used AI tools (if any) during this project. This helps demonstrate your ability to work effectively with AI assistants.

- What tools did you use (e.g., ChatGPT, Claude, GitHub Copilot)?
- How did you use them (e.g., debugging, generating boilerplate, brainstorming solutions)?
- What worked well? What didn't?

**Note: Delete this note and the content above if you didn't use AI, or replace with your own experience.**

## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@yourusername](https://www.twitter.com/yourusername)

**Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.**

## Acknowledgments

This is where you can give a hat tip to anyone who helped you out on this project. Perhaps you worked in a team or got some inspiration from someone else's solution. This is the perfect place to give them some credit.

**Note: Delete this note and edit this section's content as necessary. If you completed this challenge by yourself, feel free to delete this section entirely.**
