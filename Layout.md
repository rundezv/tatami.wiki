- [_aspect-ratio()](#_aspect-ratio())
- [_clearfix()](#_clearfix())
- [_fluid()](#_fluid())
- [_position()](#_position())
- [_sticky-footer()](#_sticky-footer())
- [_z-index()](#_z-index())


<a name="_aspect-ratio()"></a>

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


<a name="_clearfix()"></a>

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


<a name="_fluid()"></a>

# _fluid ![](https://img.shields.io/badge/%2B-v0.0.2-green.svg) ![](https://img.shields.io/badge/%E2%86%BB-v0.1.7-yellow.svg)

1次関数を利用して、画面幅に応じてプロパティの値が流動的に変化します。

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
@include _fluid($property, $lists...);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$property</code></td>
    <td>String</td>
    <td>-</td>
    <td>name of css property</td>
  </tr>
  <tr>
    <td><code>$lists...</code></td>
    <td>List...</td>
    <td>-</td>
    <td>screen width in ascending order, coordinates(screen width, size)</td>
</table>

**Example 1:**

```scss
// SCSS
body {
  @include _fluid(font-size, 320px 14px, 1024px 16px);
}
```
```css
/* CSS */
body {
  font-size: 0.875em;
}
@media (min-width: 20em) {
  body {
    font-size: calc(0.28409vw + 0.81818em);
  }
}
@media (min-width: 64em) {
  body {
    font-size: 1em;
  }
}
```

**Example 2:**

```scss
// SCSS
body {
  @include _fluid(font-size, 320px 14px, 768px 15px, 1024px 16px);
}
```
```css
/* CSS */
body {
  font-size: 0.875em;
}
@media (min-width: 20em) {
  body {
    font-size: calc(0.22321vw + 0.83036em);
  }
}
@media (min-width: 48em) {
  body {
    font-size: calc(0.39062vw + 0.75em);
  }
}
@media (min-width: 64em) {
  body {
    font-size: 1em;
  }
}
```

座標を何個でも追加できます。

**Example 3:**

```scss
// SCSS
html {
  font-size: 10px
}
body {
  @include _fluid(font-size, 320px 14px, 1024px 16px, 10px);
}
```
```css
/* CSS */
html {
  font-size: 10px;
}
body {
  font-size: 1.4em;
}
@media (min-width: 20em) {
  body {
    font-size: calc(0.28409vw + 1.30909em);
  }
}
@media (min-width: 64em) {
  body {
    font-size: 1.6em;
  }
}
```

アクセシビリティに配慮するため、`px` 値は `em` 値へ変換して出力されます。このように親要素 `html` のフォントサイズが `10px` の場合、最後の引数に `em` 値へ変換する際のベースとなるフォントサイズを指定できます。

```scss
// SCSS
html {
  font-size: 10px;
}
body {
  @include _fluid(font-size, 320px 1em, 1024px 2em, 10px);
}
```
```css
/* CSS */
html {
  font-size: 10px;
}
body {
  font-size: 1em;
}
@media (min-width: 20em) {
  body {
    font-size: calc(1.42045vw + 0.54545em);
  }
}
@media (min-width: 64em) {
  body {
    font-size: 2em;
  }
}
```

もちろんフォントサイズを `em` 値で指定する際も、ベースとなるフォントサイズは `px` 値で指定すればうまく変換されます。

**Example 4:**

```scss
// SCSS
body {
  @include _fluid(padding, 320px _rem(15px), 1024px _rem(40px));
}
```
```css
/* CSS */
body {
  padding: 0.9375rem;
}
@media (min-width: 20em) {
  body {
    padding: calc(3.55114vw + 0.22727rem);
  }
}
@media (min-width: 64em) {
  body {
    padding: 2.5rem;
  }
}
```

例えば、画面左右の余白を流動的に変化させたい場合、親要素に影響されない `rem` 単位を使うと思います。`px` で指定してしまうと `em` へ変換されてしまうため、`_rem()` 関数を使って `px` から `rem` 値へ変換することで対応できます。


<a name="_position()"></a>

# _position() ![](https://img.shields.io/badge/%2B-v0.1.5-green.svg)

<code>position</code> 関連プロパティを一括指定します。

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
@include _position($type[, $positions...]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$type</code></td>
    <td>String</td>
    <td>-</td>
    <td><code>position</code> property value</td>
  </tr>
  <tr>
    <td><code>$positions...</code></td>
    <td>List</td>
    <td>-</td>
    <td>like <code>margin</code> or <code>padding</code> property syntax
</table>

**Example 1:**

```scss
// SCSS
.element {
  @include _position(absolute, 0, 5px, 10px);
}
```
```css
/* CSS */
.element {
  position: absolute;
  top: 0;
  left: 5px;
  right: 5px;
  bottom: 10px;
}
```

数値が3つ指定された場合は、上・左右・下になります。

**Example 2:**

```scss
// SCSS
.element {
  @include _position(absolute, $left: 5px);
}
```
```css
/* CSS */
.element {
  position: absolute;
  left: 5px;
}
```

特定のプロパティにのみ値を指定する場合は変数 `$top` `$left` `$right` `$bottom` を使います。また、`null` を使って引数を指定する方法もあります。


<a name="_sticky-footer()"></a>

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


<a name="_z-index()"></a>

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