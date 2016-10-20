https://css-tricks.com/almanac/properties/f/float/

https://css-tricks.com/all-about-floats

## Layout

### 1. Sidebar

### 2. Multiple rows

e.g. 3 images a row

```css
img:nth-of-type(3n):after{
  clear:both;
}
```

## Ways to clear float

### 1. Add empty div after last float
  - add a empty div element after the last float element
  - set clear:both on it

`<div style="clear: both;"></div>`

Pros:
- div has no browser default styling
- div gets the job done and doesn't hurt anybody

### 2. Set overflow on parent
- set parent element overflow:hidden

Pros:
- the parent element will expand to contain the floats

**Be careful not to hide content or trigger unwanted scrollbars.**

### 3. Clearfix on parent
- give parent a class name "clearfix"

```css
.clearfix:after { 
  content: "";
  visibility: hidden;
  display: block;
  height: 0;
  clear: both;
}
```

