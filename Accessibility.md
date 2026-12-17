# Accessibility

GovPress is designed around WCAG accessibility guidelines. This isn't a single feature so much as a set of decisions made throughout the theme:

## Heading structure

Each page has exactly one `<h1>` — the site title on the homepage, or the post/page title elsewhere. Widget titles and other secondary headings use `<h2>` or lower, so screen reader users can navigate the page's heading outline correctly.

## Images and alt text

The site logo needs alt text to have an accessible name for its link to the homepage. If no alt text is set on the logo image, GovPress falls back to the site name automatically rather than leaving it blank.

## Keyboard navigation

* A "Skip to content" link is the first focusable element on every page, letting keyboard users bypass the header and menu.
* Interactive elements (menu toggle, search, form fields) have visible focus outlines.
* The mobile menu toggle button has a text label for screen readers, not just an icon.
* The mobile menu toggle tells screen readers whether the menu is open or closed (`aria-expanded`).
* Submenus open when you tab into them and close when you tab out.

## Color contrast

Customizer color choices (Primary Color, Primary Link Color, Primary Link Hover, Header Tagline Color) only apply in light mode. Dark mode always uses the theme's own tested, accessible dark palette instead of an admin's light-mode color choice, so a site's color scheme can never produce a low-contrast combination in dark mode. See [Light and Dark Mode](Light-and-Dark-Mode).

## Fonts

Public Sans and Font Awesome are both self-hosted with the theme rather than loaded from an external service, so page rendering doesn't depend on a third-party font provider being available or fast.
