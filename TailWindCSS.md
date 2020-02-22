## Configure for TailWindCSS

1. `npm install -D tailwindcss`
2. TailWindCSS is a plugin for PostCSS. Add to `.postcssrc`:

```js
{
   "plugins": {
     "tailwindcss": "tailwind.config.js",
     ...
   }
   ...
}
```
3. Create `tailwind.config.js` config file in root dir project:

```js
module.exports = {
   prefix: '',
   important: false,
   separator: ':',
   theme: {},
   variants: {},
   corePlugins: {},
   plugins: [],
}
```

4. Include core tailwind (at top) on our CSS file (for example, `src/css/index.css`):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

5. Edit `.stylelintrc` for avoid alert message for @tailwind unknown rule:

```js
{
   ...
   "rules": {
     ...
     "at-rule-no-unknown": [true, {
       "ignoreAtRules": ["extends", "tailwind"]
     }]
   }
   ...
}
```

### Optional: Remove unused CSS

Tailwind have a lot CSS classes. Our CSS minimal size is 700-800KB.

1. Install PurgeCSS as PostCSS plugin: `npm install -D postcss-purgecss`
2. Edit `.postcssrc`:

```js
{
   "plugins": {
     "tailwindcss": "tailwind.config.js",
     "postcss-purgecss": {
        "content": [
           ".src/**/*.html",
           ".src/**/*.vue",
           ".src/**/*.jsx"
        ]
     },
     ...
   }
   ...
}
```

Now, our CSS file is a few KBs (removed unused CSS).