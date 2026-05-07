# Grid Model in CSS

This project is a student practice folder for CSS layout and design. It follows the order I learned:
1. Fundamentals
2. Animations
3. Media Queries
4. z-index
5. Activity 1

---

## What this project is

This folder contains simple web examples using CSS. Each part has its own `index.html` and `style.css`.

- `Fundamentals/` shows basic layout and grid concepts.
- `Animations in CSS/` shows how to make shapes move and change with CSS animations.
- `Media Queries/` shows how to make web pages respond to screen size.
- `z-index/` shows how to layer elements and control what appears on top.
- `Activity 1/` is a small practice project using what I learned.

---

## What I learned

### 1. Fundamentals
- `display:inline-grid`: sets the container to grid mode and makes it behave like an inline element, so the grid can be placed next to other content.
- `grid-template-rows`: defines the row sizes in the grid, so items line up in the right vertical space.
- `grid-template-columns`: defines the column sizes, so items line up in the right horizontal space.
- `grid-gap`: creates space between grid rows and columns, which makes the layout cleaner.
- `place-items:center`: centers items inside their grid cells, so content looks balanced.
- `grid-column-start` / `grid-column-end`: chooses where a grid item starts and ends horizontally, so it can span more than one column.
- `place-self:start`: places a single grid item at the start of its cell, so it does not stay in the center.

### 2. Animations
- `animation-name`: connects the element to a set of animation steps in `@keyframes`, so the browser knows what to animate.
- `animation-duration`: decides how long the animation runs, so the movement is slower or faster.
- `animation-timing-function`: controls the speed curve of the animation, so it can ease in or out smoothly.
- `animation-delay`: waits before starting the animation, so the effect begins after a pause.
- `animation-iteration-count`: sets how many times the animation repeats, so it can play once or several times.
- `animation-direction`: makes the animation reverse on alternate cycles, so it can go back and forth.
- `@keyframes`: defines the animation steps, so colors and sizes can change over time.

### 3. Media Queries
- `@media(width:400px)`: changes styles when the screen width is 400px, so the page can adjust at that exact width.
- `@media(min-width:400px)`: applies styles when the screen is at least 400px wide, so the design works on larger screens.
- `@media(max-width:900px)`: applies styles when the screen is 900px or smaller, so the page can adapt for smaller devices.
- `@media(min-width:300px) and (max-width:400px)`: applies styles only in a small width range, so the layout can be tuned for specific sizes.
- `@media(orientation : landscape)`: changes styles when the device is wider than it is tall, so the design looks good in landscape mode.

### 4. z-index
- `position:relative`: lets the element move from its normal position while still staying in the layout.
- `z-index:4`: moves the item above other items, so it appears on top.
- `bottom:50px`: shifts the item up from its normal place, so it overlaps other elements.
- stacking order: controls which element is above or below, so overlapping design works correctly.

### 5. Activity 1
- `display:grid`: creates a grid layout for the container, so items can be placed in rows and columns.
- `grid-template-rows:repeat(12,1fr)`: makes 12 equal rows, so the layout fits into a 12-row structure.
- `grid-template-columns:repeat(12,1fr)`: makes 12 equal columns, so the layout fits into a 12-column structure.
- `row-gap` / `column-gap`: adds space between rows and columns, so the grid items are separated cleanly.
- `grid-column-start` / `grid-column-end`: places items across columns, so sections like header and sidebar span the right width.
- `grid-row-start` / `grid-row-end`: places items across rows, so sections fill the correct vertical space.

---

## Notes

- This is a beginner project.
- The order matches what I learned.
- The code uses simple examples and real CSS terms.
