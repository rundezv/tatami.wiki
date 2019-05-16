- [_aspect-ratio()](https://github.com/takamoso/tatami/wiki/Layout#_aspect-ratio-)
- [_clearfix()](https://github.com/takamoso/tatami/wiki/Layout#_clearfix-)
- [_sticky-footer()](https://github.com/takamoso/tatami/wiki/Layout#_sticky-footer-)
- [_z-index()](https://github.com/takamoso/tatami/wiki/Layout#_z-index-)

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


# _clearfix() ![](https://img.shields.io/badge/%2B-v0.1.1-green.svg)

`float` の解除をします。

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
@include _clearfix;
</code></pre>
    </td>
  </tr>
</table>

**Example:**

```scss
// SCSS
.element {
  @include _clearfix;
}
```
```css
/* CSS */
.element::after {
  display: block;
  content: '';
  clear: both;
}
```


# _sticky-footer() ![](https://img.shields.io/badge/%2B-v0.0.2-green.svg)

内容が少ない場合でも、フッターを常に下部に固定します。

<table>
  <tr>
    <th>Parameter</th>
    <th>Type</th>
    <th>Default</th>
    <th colspan="2">Description</th>
  </tr>
  <tr>
    <td colspan="5">
      <pre lang="scss"><code>
@include _sticky-footer([$main, $footer, $type]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$main</code></td>
    <td>String</td>
    <td><code>.main</code></td>
    <td colspan="2">main selector (required if <code>$type</code> is <code>table</code> or <code>flex</code>)</td>
  </tr>
  <tr>
    <td><code>$footer</code></td>
    <td>String</td>
    <td><code>.footer</code></td>
    <td colspan="2">footer selector (required if <code>$type is <code>flex</code> or <code>sticky</code>)</td>
  </tr>
  <tr>
    <td rowspan="5"><code>$type</code></td>
    <td rowspan="5">String</td>
    <td rowspan="5"><code>flex</code></td>
    <td colspan="2">method to use</td>
  </tr>
  <tr>
    <td><code>table</code></td>
    <td>use <code>display: table;</code></td>
  </tr>
  <tr>
    <td><code>flex</code></td>
    <td>use <code>display: flex;</code></td>
  </tr>
  <tr>
    <td><code>grid</code></td>
    <td>use <code>display: grid;</code></td>
  </tr>
  <tr>
    <td><code>sticky</code></td>
    <td>use <code>position: sticky;</code></td>
  </tr>
</table>

**Example 1:**

![](https://user-images.githubusercontent.com/35029412/57773041-0962bc00-7752-11e9-9a7b-bd62d98666a4.png)

```html
<html>
<body>
  <div class="main">main</div>
  <div class="footer">footer</div>
</body>
</html>
```
```scss
// SCSS
@include _sticky-footer();
````
```css
/* CSS */
html, body {
  height: 100%;
}
body {
  display: flex;
  flex-direction: column;
}
.main {
  flex: 1 0 auto;
}
.footer {
  flex-shrink: 0;
}
```

**Example 2:**

![](https://user-images.githubusercontent.com/35029412/57773041-0962bc00-7752-11e9-9a7b-bd62d98666a4.png)

```html
<html>
<body>
  <div>main</div>
  <div>footer</div>
</body>
</html>
```
```scss
// SCSS
@include _sticky-footer($type: grid);
```
```css
/* CSS */
html, body {
  height: 100%;
}
body {
  display: grid;
  grid-template-rows: 1fr auto;
}
```


# _z-index() ![](https://img.shields.io/badge/%2B-v0.0.2-green.svg)

`z-index` 値を自動的に算出します。

<table>
  <tr>
    <th>Parameter</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td colspan="5">
      <pre lang="scss"><code>
@include _z-index($keys...);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$keys...</code></td>
    <td>List</td>
    <td>-</td>
    <td>array of map keys</td>
  </tr>
</table>

**Example 1:**

```scss
// SCSS
// Before import @takamoso/tatami
$_z-indexes: (
  header,
  main,
  footer
);

@import '~@takamoso/tatami';

.header {
  z-index: _z-index(header);
}
.main {
  z-index: _z-index(main);
}
.footer {
  z-index: _z-index(footer);
}
```
```css
/* CSS */
.header {
  z-index: 1;
}
.main {
  z-index: 2;
}
.footer {
  z-index: 3;
}
```

**Example 2:**

```scss
// SCSS
// Before import @takamoso/tatami
$_z-indexes: (
  header,
  main,
  footer
);
$_z-index-reverse: true;

@import '~@takamoso/tatami';

.header {
  z-index: _z-index(header);
}
.main {
  z-index: _z-index(main);
}
.footer {
  z-index: _z-index(footer);
}
```
```css
/* CSS */
.header {
  z-index: 3;
}
.main {
  z-index: 2;
}
.footer {
  z-index: 1;
}
```

変数 `$_z-index-reverse` を `true` にすると逆順で出力します。

**Example 3:**

```scss
// SCSS
// Before import @takamoso/tatami
$_z-indexes: (
  header: (),
  main: (
    aside,
    left,
    right 
  ),
  footer: ()
);

@import '~@takamoso/tatami';

.main .left {
  z-index: _z-index(main, left);
}
.main .right {
  z-index: _z-index(main, right);
}
```
```css
/* CSS */
.main .left {
  z-index: 2;
}
.main .right {
  z-index: 3;
}
```

ネストする際に下階層がない場合は空配列 `()` を指定しておきます。