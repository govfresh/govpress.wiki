# Accessibility

GovPress meets WCAG 2.2 AA, and every WCAG 2.2 AAA rule that a theme can control. This isn't a single feature so much as a set of decisions made throughout the theme.

The theme is checked with axe-core (rules wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa and wcag2aaa) and by hand, in light and dark mode, left-to-right and right-to-left, at desktop and phone widths.

Some AAA rules are about what you write, not how the theme looks. See [What site owners need to do](#what-site-owners-need-to-do).

## Heading structure

Each page has exactly one `<h1>` — the site title on the homepage, or the post/page title elsewhere. Widget titles and other secondary headings use `<h2>` or lower, so screen reader users can navigate the page's heading outline correctly.

## Post bylines

Posts show "Posted on *date* by *author*". If a post has no author (for example, posts brought in by an import), GovPress leaves out the "by" part instead of printing an empty author link that screen readers would announce with no name.

## Images and alt text

The site logo needs alt text to have an accessible name for its link to the homepage. If no alt text is set on the logo image, GovPress falls back to the site name automatically rather than leaving it blank.

## Keyboard navigation

* A "Skip to content" link is the first focusable element on every page, letting keyboard users bypass the header and menu.
* Everything you can tab to gets the same strong focus ring: 3px thick, 2px away from the element. It's blue on light backgrounds and white on the blue menu, hero and banner, so it always has strong contrast. Focus and pressing a button only add an outline or shadow, never a size change, so the page doesn't jump as you tab through it.
* The mobile menu toggle button has a text label for screen readers, not just an icon.
* The mobile menu toggle tells screen readers whether the menu is open or closed (`aria-expanded`).
* Submenus open when you tab into them and close when you tab out.
* Keyboard focus never lands on something you can't see. If "Display Site Title and Tagline" is off, the site title is still in the page for screen readers. With a logo set, Tab skips the hidden title and goes to the logo, which already links home. With no logo, the title shows up when it gets focus, so there is still a visible link home.

## Color contrast

Customizer color choices (Primary Color, Primary Link Color, Primary Link Hover, Header Tagline Color) only apply in light mode. Dark mode always uses the theme's own tested, accessible dark palette instead of an admin's light-mode color choice, so a site's color scheme can never produce a low-contrast combination in dark mode. See [Light and Dark Mode](Light-and-Dark-Mode).

### Homepage hero

Text in the homepage hero widget area (such as the "How can we help you?" search label) sits on a darker card over the Primary Color. White text on the default blue card has a contrast of 11.99:1, well above the 7:1 that WCAG AAA asks for. If you pick a custom Primary Color, the card stays a shade darker than it, so white text keeps more contrast than it has on the Primary Color alone.

### Links in text

Links inside post text, excerpts, comments and bylines are underlined, so they don't rely on color alone to stand out from the words around them.

### Color pairs

Every text color has at least 7:1 contrast with the background it sits on.

| Pair | Light | Dark |
|---|---|---|
| Text on page | `#1c1d1f` on `#f8f8f8`: 15.88:1 | `#f0f0f1` on `#1b1b1b`: 15.12:1 |
| Muted text (dates, tags) on page | `#4a4a4a` on `#f8f8f8`: 8.34:1 | `#c6cace` on `#2d2e30`: 8.25:1 |
| Link on page | `#1a4480` on `#f8f8f8`: 9.06:1 | `#8ec1ff` on `#2d2e30`: 7.26:1 |
| Link hover on page | `#162e51` on `#f8f8f8`: 12.81:1 | `#b8d8ff` on `#2d2e30`: 9.26:1 |
| White text on Primary Color (menu, banner, buttons) | `#fff` on `#1a4480`: 9.62:1 | `#fff` on `#2d2e30`: 13.59:1 |
| Form field and button edges | `#71767a` on `#fff`: 4.59:1 | `#a9aeb1` on `#2d2e30`: 6.07:1 |
| Select list arrow | `#1c1d1f` on `#fff`: 16.87:1 | `#f0f0f1` on `#2d2e30`: 11.93:1 |
| Checked checkbox and radio | `#1a4480` on `#fff`: 9.62:1 | `#8ec1ff` on `#2d2e30`: 7.26:1 |

Form field and button edges only need 3:1 (WCAG 1.4.11). They're listed because they're the edges you see.

The Customizer warns you when a color you pick is below 7:1. Turn on **Keep AAA contrast** (Appearance > Customize > Accessibility) to have GovPress ignore any such color. See [Customizer Configuration](Customizer-Configuration).

### Form controls

GovPress sets `color-scheme: light dark`, so the browser draws its own parts of a form (checkboxes, radios, select menus, date pickers, spin buttons, scrollbars) in the visitor's mode. Before this, they stayed light in dark mode, and some fields showed light text on a white box.

Every kind of text field (text, email, URL, phone, password, search, number, date, time, date and time, month, week, and fields with no type) and every select list gets the same colors, edge and 44px height. A label that wraps its checkbox or radio is 44px tall, so the whole line can be clicked. Select lists draw their own arrow, since Safari won't size a native one. In high contrast mode they go back to the native look.

Edges and icons the browser draws, measured in Chrome, Firefox and Safari, light and dark. All are at least 3:1 (WCAG 1.4.11):

| Part | Lowest measured |
|---|---|
| Unchecked checkbox edge | 3.68:1 (Chrome dark) |
| Unchecked radio edge | 3.49:1 (Chrome dark) |
| Date, time and calendar icons | 5.26:1 (Firefox light) |
| Number spin buttons | 3.43:1 (Firefox light) |
| Search clear (x) button | 5.26:1 (Safari dark) |

Safari has no calendar icon, and Firefox has no search clear button or month and week pickers, so those don't apply there.

Known gap: in Safari, an empty date or time field shows today's date in a light gray the browser picks (2.15:1 in light mode, 4.92:1 in dark). CSS can't change that gray without also changing a filled-in date, so it is left as is. The theme has no date fields of its own. Only plugin forms would show this.

## WCAG 2.2 AAA

| Rule | GovPress | How |
|---|---|---|
| 1.2.6 to 1.2.9 Sign language, extended audio description, media alternative, live audio | Site owner | About your videos and audio. |
| 1.3.6 Identify Purpose | Yes | Every area is a named landmark: banner, Primary menu, Icon Menu, Breadcrumb, main content, Sidebar, footer areas. Each search form is named after its label. Comment form fields use `autocomplete`. |
| 1.4.6 Contrast (Enhanced) | Yes | All text 7:1 or more (see Color pairs). |
| 1.4.7 Low or No Background Audio | Site owner | About your audio. |
| 1.4.8 Visual Presentation | Yes | Lines of text stay under 80 characters, paragraphs have extra space between them, text is never justified, and pages work at 200% text size with no sideways scrolling. Colors follow the visitor's light or dark setting, and high contrast mode works. |
| 1.4.9 Images of Text (No Exception) | Yes | The theme uses no pictures of text. Logos are allowed. |
| 2.1.3 Keyboard (No Exception) | Yes | Everything works by keyboard. |
| 2.2.3 to 2.2.6 Timing, interruptions, timeouts | Yes | The theme has no timers, auto-updates or timeouts. |
| 2.3.2 Three Flashes | Yes | Nothing flashes. |
| 2.3.3 Animation from Interactions | Yes | If a visitor's device is set to reduce motion, nothing fades or slides. |
| 2.4.8 Location | Yes | The current page in the menu is bold and underlined, not just a different color. Optional breadcrumbs (Customizer > Accessibility) show where you are. |
| 2.4.9 Link Purpose (Link Only) | Yes, for theme links | "Continue reading", "Leave a comment", "Edit" and the next and previous post links include the post title for screen readers. Links you write are up to you. |
| 2.4.10 Section Headings | Yes, for theme areas | Widgets and sections have headings. Use headings in your own long posts. |
| 2.4.12 Focus Not Obscured (Enhanced) | Yes | Nothing sticks to the top or bottom of the screen and covers focus. |
| 2.4.13 Focus Appearance | Yes | See Keyboard navigation. |
| 2.5.5 Target Size (Enhanced) | Yes | Buttons, form fields, menu links, tags, breadcrumbs, widget lists, pagination and comment links are at least 44 by 44 pixels. Links inside sentences are allowed to be smaller. |
| 2.5.6 Concurrent Input Mechanisms | Yes | Mouse, touch and keyboard all work, together or on their own. |
| 3.1.3 to 3.1.6 Unusual words, abbreviations, reading level, pronunciation | Theme text, yes | The theme's own messages (404, no results, comments) are short and plain. Your own writing is up to you. |
| 3.2.5 Change on Request | Yes | Nothing opens a new window or changes the page unless you ask. |
| 3.3.5 Help | Yes | The comment form says what happens after you submit. The no-results page says how to search again. |
| 3.3.6 Error Prevention (All) | WordPress | The comment form is part of WordPress itself. |
| 3.3.9 Accessible Authentication (Enhanced) | WordPress | Login is part of WordPress itself. |

## What site owners need to do

The theme can't do these for you:

* Give every image alt text that says what it shows, or leave it empty if the image is only decoration
* Add captions to videos, and a transcript to audio. For AAA, also add sign language and extended audio description
* Write link text that makes sense on its own, like "Download the 2026 budget (PDF)", not "click here"
* Use headings (Heading 2, Heading 3) to break up long pages, in order
* Write in plain language, about an 8th-grade reading level. Spell out abbreviations the first time, and explain unusual words
* When you add content to a hero or banner widget, keep text white on the dark background
* Keep "Keep AAA contrast" on, or pick colors with no warning under them

## Fonts

Public Sans and Font Awesome are both self-hosted with the theme rather than loaded from an external service, so page rendering doesn't depend on a third-party font provider being available or fast.
