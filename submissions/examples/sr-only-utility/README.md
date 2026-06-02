# sr-only Utility

## What does this do?
It provides an `.sr-only` utility class that visually hides text while keeping it available to screen readers.

## How is it used?
Apply the class to text that should be announced by assistive technology but not shown on screen.

```html
<button type="button" class="icon-button">
  <svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">...</svg>
  <span class="sr-only">Search</span>
</button>
```

The demo also includes a skip link pattern:

```html
<a class="skip-link" href="#main-content">Skip to main content</a>
```

## Why is it useful?
It improves accessibility by giving non-text UI elements an accessible name and by supporting keyboard and screen-reader users without changing the visual layout.
