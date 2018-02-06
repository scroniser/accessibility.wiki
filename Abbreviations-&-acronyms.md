The following example reads "BBC" but uses the title as a fallback:
```html
<abbr title="British Broadcasting Corporation">BBC</abbr>
```

```html
Director: <span aria-label="Mister">Mr</span> Smith
```

Points to note:
* `abbr` is not a focusable element whereas `span` is focusable.
* Consider these alternatives to `abbr`:
  * Providing the expansion or explanation of an abbreviation
  * Providing the first use of an abbreviation immediately before or after the expanded form
  * Linking to definitions

[Source](https://stackoverflow.com/questions/32888344/abbr-element-aria-label-or-title-attribute)