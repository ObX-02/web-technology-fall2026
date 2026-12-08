# Lab 4 — Part D answers

## One-word answers

Write ONE word after each colon, from the choices in brackets. Don't change anything else on the line.

- W1 By default, `justify-content` works along which axis (main / cross):main
- W2 By default, `align-items` works along which axis (main / cross):cross
- W3 With `flex-direction: column`, `justify-content` moves items in which direction (horizontal / vertical):vertical
- W4 By default, is an `<a>` element block or inline (block / inline):inline

## Explain it

Write at least 2 full sentences under each "Your answer:" line, in your own
words. Don't delete or change the question lines.

## Q1. Setting `width` on the menu links did nothing until you added `display: inline-block`. Why?

An HTML <a> element is inline by default. The width property does not normally work on inline elements. When we use display: inline-block, we can set a specific width for the link.
## Q2. Does `display: flex` go on the parent or on the children? What happens to the children when you add it?

We apply display: flex to the parent element, not the children. Its direct children automatically become flex items. By default, Flexbox arranges these items in a horizontal row.