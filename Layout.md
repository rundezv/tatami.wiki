# _aspect-ratio() ![](https://img.shields.io/badge/%2B-v0.1.3-green.svg)

アスペクト比の固定をします。

<table>
  <tr>
    <th>Parameter</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td colspan="4">
      <pre lang="scss"><code>
@include _aspect-ratio($width, $height[, $selector, $fit]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$width</code></td>
    <td>Number</td>
    <td>-</td>
    <td>width ratio</td>
  </tr>
  <tr>
    <td><code>$height</code></td>
    <td>Number</td>
    <td>-</td>
    <td>height ratio</td>
  </tr>
  <tr>
    <td><code>$selector</code></td>
    <td>String</td>
    <td><code>null</code></td>
    <td>selector to be fixed aspect ratio</td>
  </tr>
  <tr>
    <td><code>$fit</code></td>
    <td>Boolean</td>
    <td><code>false</code></td>
    <td>whether adjust the height or not when text doesn't fit into aspect fixed element</td>
  </tr>
</table>

**Example 1:**

```html
<div class="parent">
  <div class="child">3:2</div>
</div>
```
```scss
// SCSS
.parent {
  @include _aspect-ratio(3, 2, '> .child');
}
```
```css
/* CSS */
.parent {
  position: relative;
}
.parent::before {
  display: block;
  padding-top: 66.66667%;
  content: '';
}
.parent > .child {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
```

**Example 2:**

```html
<div class="element">3:2</div>
```
```scss
// SCSS
.element {
  @include _aspect-ratio(3, 2, $fit: true);
}
```
```css
/* CSS */
.element::before {
  float: left;
  padding-top: 66.66667%;
  content: '';
}
.element::after {
  display: block;
  content: '';
  clear: both;
}
```

3:2 のアスペクト比が固定された領域をはみ出した場合は、内容に合わせて高さが自動調整されます。