# [TICKET-W2] Hiil Café website

**Client:** Hiil Café, a small coffee shop in Hargeisa
**Week:** 2 · **Time box:** until next week's Session 1

## Context

Hiil Café takes all its orders by phone and has no website. The owner wants a simple site customers can check for the menu and opening hours. Some regular customers use screen readers, so it must be accessible.

## What to build

A 3-page website in plain HTML (no CSS yet, that's week 3):

1. **Home** (`index.html`): café name, a short welcome, opening hours, a photo of the café
2. **Menu** (`menu.html`): the menu below, grouped by category, with prices
3. **Contact** (`contact.html`): address, phone, and a contact form (name, email, message)

Every page has the same header with navigation to all three pages, and the same footer.

### Content

**Opening hours:** Saturday–Thursday 07:00–21:00, Friday 14:00–21:00
**Address:** Road 1, near Liberty Park, Hargeisa
**Phone:** +252 63 000 0000

| Category | Item | Price (USD) |
| --- | --- | --- |
| Coffee | Espresso | 1.50 |
| Coffee | Cappuccino | 2.50 |
| Coffee | Somali spiced coffee | 2.00 |
| Tea | Shaah (spiced tea) | 1.00 |
| Tea | Mint tea | 1.00 |
| Food | Sambuusa (3 pieces) | 1.50 |
| Food | Canjeero with honey | 2.00 |
| Food | Chicken wrap | 4.00 |

## Acceptance criteria

- [ ] Three pages, linked to each other through a `<nav>` in a `<header>` on every page
- [ ] Each page has one `<h1>`, and headings go in order (no jumping from `h1` to `h4`)
- [ ] Main content sits in `<main>`, and the footer in `<footer>`
- [ ] The menu uses a `<table>` (with `<caption>` and `<th>`) or lists grouped under headings
- [ ] Opening hours use `<time>` elements
- [ ] Every image has a meaningful `alt` (or `alt=""` if it's purely decorative)
- [ ] Every form field has a `<label>` connected to it with `for` and `id`
- [ ] Email field uses `type="email"`; name and email are `required`
- [ ] Every page has `lang="en"`, a `<title>` and `<meta name="viewport">`
- [ ] Lighthouse accessibility score of 90 or more on every page (Chrome DevTools → Lighthouse)

## Definition of done

- [ ] All acceptance criteria met
- [ ] Pushed to your fork on a branch, with a pull request open
- [ ] Screenshot of your three Lighthouse scores added to the pull request

## Out of scope

Styling with CSS, JavaScript, making the form actually send messages.

## Getting started

```bash
git clone https://github.com/<you>/cafe-site-starter.git
cd cafe-site-starter
git switch -c my-solution
```

Open `index.html` in your browser. The TODO comments in each file tell you what goes where.

## Resources

- [MDN: HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)
- [MDN: Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
- [W3C: Introduction to accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)
