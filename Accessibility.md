# Accessibility

GovPress is designed around WCAG accessibility guidelines. This isn't a single feature so much as a set of decisions made throughout the theme.

The theme is checked against WCAG 2.2 AA with axe-core (rules wcag2a, wcag2aa, wcag21a, wcag21aa and wcag22aa), plus a keyboard check, in light and dark mode, left-to-right and right-to-left, at desktop and phone widths.

## Heading structure

Each page has exactly one `<h1>` — the site title on the homepage, or the post/page title elsewhere. Widget titles and other secondary headings use `<h2>` or lower, so screen reader users can navigate the page's heading outline correctly.

## Post bylines

Posts show "Posted on *date* by *author*". If a post has no author (for example, posts brought in by an import), GovPress leaves out the "by" part instead of printing an empty author link that screen readers would announce with no name.

## Images and alt text

The site logo needs alt text to have an accessible name for its link to the homepage. If no alt text is set on the logo image, GovPress falls back to the site name automatically rather than leaving it blank.

## Keyboard navigation

* A "Skip to content" link is the first focusable element on every page, letting keyboard users bypass the header and menu.
* Interactive elements (menu toggle, search, form fields) have visible focus outlines. Focus and pressing a button only add an outline or shadow, never a size change, so the page doesn't jump as you tab through it.
* The mobile menu toggle button has a text label for screen readers, not just an icon.
* The mobile menu toggle tells screen readers whether the menu is open or closed (`aria-expanded`).
* Submenus open when you tab into them and close when you tab out.
* Keyboard focus never lands on something you can't see. If "Display Site Title and Tagline" is off, the site title is still in the page for screen readers. With a logo set, Tab skips the hidden title and goes to the logo, which already links home. With no logo, the title shows up when it gets focus, so there is still a visible link home.

## Color contrast

Customizer color choices (Primary Color, Primary Link Color, Primary Link Hover, Header Tagline Color) only apply in light mode. Dark mode always uses the theme's own tested, accessible dark palette instead of an admin's light-mode color choice, so a site's color scheme can never produce a low-contrast combination in dark mode. See [Light and Dark Mode](Light-and-Dark-Mode).

### Homepage hero

Text in the homepage hero widget area (such as the "How can we help you?" search label) sits on a darker card over the Primary Color. White text on the default blue card has a contrast of 9.02:1, well above the 4.5:1 that WCAG AA asks for. If you pick a custom Primary Color, the card stays a shade darker than it, so white text keeps more contrast than it has on the Primary Color alone.

### Links in text

Links inside post text, excerpts and comments are underlined, so they don't rely on color alone to stand out from the words around them.

## Fonts

Public Sans and Font Awesome are both self-hosted with the theme rather than loaded from an external service, so page rendering doesn't depend on a third-party font provider being available or fast.
