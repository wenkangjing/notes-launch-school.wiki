## Basics
### Head

`head` link, metadata, title, script, style sheets. like header files in C/C++
`link` multiple occurs in `head`


### Large Pieces

`body` content of HTML document, only one.

`main` main content of `body`

`article` can contain 'header', 'section', 'footer'

`section`: A general rule is that the section element is appropriate only if the element's contents would be listed explicitly in the document's outline.

`aside` sidebars, related links, etc

`figure` `figcaption`

`nav` navigation, usually contains `ul`, `li`

`address` supplies contact information for its nearest 'article' or 'body' ancestor; in the latter case, it applies to the whole document. Can be placed inside `footer`. rendered `i` or `em`

### Commonly Used

`div` no special meaning at all

`span` does not inherently represent anything

`h1 ~ h6` Avoid skipping heading levels. Just One `h1` per `section`.

`p` is paragraph

`blockquote` is quotation `cite` attribute providing source URL, rendered indent

`q` short inline quote wrapped by ""

`cite` wrapped by [], e.g. `<cite>[ISO-0000]</cite>.`

`code` 

`time` machine-readable translation

`br` line break, not for gap between elements

`details` contains`summary `element, click to view detailed info

### List

`dl` `dt` `dd` description list, aka definition list

`dfn` 

`ul` `ol` `li` list elements, rendered indent

### Form

`form` to submit data to server

`fieldset` group controls within a form

`legend` represents a caption of its parent `fieldset`

`optgroup` within `select`, to group `select`

`input`

`label` for attribute, ref by ID or wrap control. 

### Table

`table` contains `thead`, `tbody`, `tfoot`

`caption` for `table` only

`tr` table row

`th` `td` header cell and normal data cell

### others

`abbr` Many user agents present this as a tooltip. 

`small` smaller

`strong` stronger, bold

`sub` shorter, smaller

`sup` higher, smaller

`u` underline

`s` strikethrough, like `del`

`del` line through

`abbr` Many user agents present this as a tooltip. 

`kbd` keyboard input element, e.g. `<kbd>Ctrl</kbd> + <kbd>S</kbd>`

`samp` identify sample output from a computer program. It is usually displayed in the browser's default monotype font (such as Lucida Console).


## DO NOT

### Don’t use section as a wrapper for styling. 

`section` is not a wrapper, a semantic section help construct a document outline. 

### Don't over use header. 

`header` represents introductory or navigations

### Not every image is a figure. 

Your logo is not a figure. Figure can be more than an image