# Light and Dark Mode

GovPress automatically switches between a light and dark color scheme based on the visitor's own device or browser setting. There's no toggle in the theme — it simply follows what each visitor has already chosen at the OS or browser level.

## What changes in dark mode

* Background, text, and surface colors switch to a tested dark palette. Text and links have at least 7:1 contrast (WCAG AAA) in both modes
* The site banner uses a fixed neutral dark color instead of the site's Primary Color, so it never clashes with the dark background
* Links stay a similar blue in both modes for consistency
* The browser's own UI (address bar color on mobile) matches the active mode
* The theme sets `color-scheme: light dark`, so the parts the browser draws itself also switch: checkboxes, radios, select lists and their open menus, date and time pickers, number spin buttons, the search clear button and scrollbars
* Embedded content (an `<iframe>`) that doesn't declare its own color scheme shows on a white background in dark mode, so its dark text stays readable. Embeds that support dark mode blend in

## Dark Mode Logo

If your logo doesn't work well on a dark background, upload a separate one under Appearance > Customize > Site Identity > Dark Mode Logo. It's shown automatically to visitors in dark mode; visitors in light mode still see your regular logo. If no Dark Mode Logo is set, the regular logo is used in both modes.

## What you can't override

Primary Color and the other Customizer color settings (see [Customizer Configuration](Customizer-Configuration)) only apply in light mode — dark mode is intentionally not configurable, so the theme can guarantee its dark palette always meets contrast requirements.
