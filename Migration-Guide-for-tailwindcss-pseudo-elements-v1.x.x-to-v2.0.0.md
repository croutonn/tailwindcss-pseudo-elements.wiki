## 1. Plugin Options
The location where `customPseudoElements` and `customPseudoClasses` are written changes.

```js
module.exports = {
  // customPseudoElements: ['foo'],
  // customPseudoElements: ['bar'],
  plugins: [
    require('tailwindcss-pseudo-elements')({
      customPseudoClasses: ['foo'],
      customPseudoElements: ['bar'],
    }),
  ],
}
```

## 2. Variant Name
The underbar-delimited naming convention is deprecated and is more intuitive.

```js
module.exports = {
  variants: {
    extend: {
      textColor: [
        // 'hover_before',
        // 'foo_bar',
        'hover::before',
        'hover::after',
        'foo::bar',
        'checked:hover::before'
      ],
    },
  },
}
```

```css
/* @variants hover_after */
@variants hover::after {
}
```

