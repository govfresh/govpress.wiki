# Development

No build step for everyday work. Edit `style.css` and `js/navigation.js` directly, then reload the page.

```
git clone https://github.com/govfresh/govpress.git
cd govpress
npm install
```

`npm install` adds one dev dependency, [cssjanus](https://github.com/cssjanus/cssjanus), which has no dependencies of its own.

## Release commands

These need [Node.js](https://nodejs.org/) and [WP-CLI](https://wp-cli.org/).

* `npm run rtl` — make `style-rtl.css` from `style.css`
* `npm run pot` — make the `languages/govpress.pot` translation file with `wp i18n make-pot`
* `npm run release` — both

## WordPress.org theme page

The page at https://wordpress.org/themes/govpress/ is built from the theme files. It changes only when a new version is uploaded and approved.

* `style.css` `Description:` line — the main text. Its first sentences become the Google snippet, so keep "government websites" in the first sentence.
* `style.css` `Tags:` line — the filters the theme shows up under. Use only tags from the WordPress.org list, and only for features the theme has.
* `readme.txt` — the same description, plus install steps, questions, changelog and the copyright of bundled fonts and icons. Add each release to its `== Changelog ==`.

Keep the copy at a 6th grade reading level, in plain language and active voice. `npm run rtl` copies the `style.css` header into `style-rtl.css`.

## Source structure

* `style.css` — the theme's styles. Edit it directly. Use the `--color-*` custom properties at the top for colors.
* `js/navigation.js` — the primary menu toggle and submenu keyboard focus. Plain JavaScript, no jQuery.
* `js/customizer.js` — live preview in the Customizer.
* `inc/` — theme functionality, one file per concern (Customizer, layout options, head meta, structured data, etc.)
* `templates/` — selectable page templates

## Contributing

Open an issue or pull request on [GitHub](https://github.com/govfresh/govpress).
