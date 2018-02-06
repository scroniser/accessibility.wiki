Order of Fallbacks - assistive technology looks for the associated text using the following elements (in order):

* Text content if it's a text node.
* aria-labelledby
* aria-label
* alt (for an image)
* title (only if there is no text content)
* label (for a control)
* placeholder (for an input element)
* recursive calls to children

[Source](https://stackoverflow.com/questions/32888344/abbr-element-aria-label-or-title-attribute)