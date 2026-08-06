# Development

Requires [Node.js](https://nodejs.org/) and [Grunt](https://gruntjs.com/).

```
git clone https://github.com/govfresh/govpress.git
cd govpress
npm install
```

## Build commands

* `npx grunt` — compile `scss/style.scss` to `style.css` and run autoprefixer
* `npx grunt watch` — recompile automatically on file changes
* `npx grunt release` — full build: compile CSS, concatenate/minify JS, generate the `.pot` translation file and `style-rtl.css`

## Source structure

* `scss/style.scss` — source styles; `style.css` is generated, don't edit it directly
* `js/` — individual scripts are concatenated and minified into `js/combined-min.js` by the `concat` and `uglify` Grunt tasks
* `inc/` — theme functionality, one file per concern (Customizer, layout options, head meta, structured data, etc.)
* `templates/` — selectable page templates

## Contributing

Open an issue or pull request on [GitHub](https://github.com/govfresh/govpress).
