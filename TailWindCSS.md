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

```zsh
npx tailwindcss init
```

or

```js
module.exports = {
  future: {
    // removeDeprecatedGapUtilities: true,
    // purgeLayersByDefault: true,
  },
  purge: [],
  theme: {
    extend: {},
  },
  variants: {},
  plugins: [],
};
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

By default tailwind generates a lot of classes you will most likely not use. A base tailwind css file will be 190.2kB gzipped. Because of this Tailwind makes use of PurgeCSS to remove unused classes and reduce file size on production.

To enable it you only need to tell tailwind where to look for your classes in your code:

1. In the tailwind.config.js provide an array of paths to your templates in the **purge** key.

```js
// tailwind.config.js
module.exports = {
  purge: ['./src/**/*.html', './src/**/*.vue', './src/**/*.jsx'],
  theme: {},
  variants: {},
  plugins: [],
};
```

Now, our CSS file is a few KBs lighter (removed unused CSS).