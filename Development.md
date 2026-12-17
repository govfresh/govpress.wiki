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

## Source structure

* `style.css` — the theme's styles. Edit it directly. Use the `--color-*` custom properties at the top for colors.
* `js/navigation.js` — the primary menu toggle and submenu keyboard focus. Plain JavaScript, no jQuery.
* `js/customizer.js` — live preview in the Customizer.
* `inc/` — theme functionality, one file per concern (Customizer, layout options, head meta, structured data, etc.)
* `templates/` — selectable page templates

## Contributing

Open an issue or pull request on [GitHub](https://github.com/govfresh/govpress).
