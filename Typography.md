- [_font-face()](#_font-face())
- [_justify()](#_justify())
- [_truncate()](#_truncate())


<a name="_font-face()"></a>

# _font-face() ![](https://img.shields.io/badge/%2B-v0.1.5-green.svg)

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
@include _font-face($name, $path[, $weight, $style, $types, $display, $unicodes]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$name</code></td>
    <td>String</td>
    <td>-</td>
    <td>font name</td>
  </tr>
  <tr>
    <td><code>$path</code></td>
    <td>String</td>
    <td>-</td>
    <td>font path</td>
  </tr>
  <tr>
    <td><code>$weight</code></td>
    <td>Number</td>
    <td><code>null</code></td>
    <td>font weight</td>
  </tr>
  <tr>
    <td><code>$style</code></td>
    <td>Number</td>
    <td><code>null</code></td>
    <td>font style</td>
  </tr>
  <tr>
    <td><code>$types</code></td>
    <td>List</td>
    <td><code>eot woff woff2</code></td>
    <td>font types</td>
  </tr>
  <tr>
    <td><code>$display</code></td>
    <td>String</td>
    <td><code>null</code></td>
    <td><code>font-display</code> value</td>
  </tr>
  <tr>
    <td><code>$unicodes</code></td>
    <td>List</td>
    <td><code>null</code></td>
    <td><code>unicode-range</code> value</td>
  </tr>
</table>

**Example 1:**

```scss
// SCSS
@include _font-face(NotoSansJP, '../NotoSansCJKjp-Regular', 400, normal);
```
```css
/* CSS */
@font-face {
  font-family: "NotoSansJP";
  font-style: normal;
  font-weight: 400;
  src: url("../NotoSansCJKjp-Regular.eot");
  src: url("../NotoSansCJKjp-Regular.eot?") format("embedded-opentype"),
       url("../NotoSansCJKjp-Regular.woff") format("woff"),
       url("../NotoSansCJKjp-Regular.woff2") format("woff2");
}
```

**Example 2:**

```scss
// SCSS
@include _font-face(NotoSansJP, '../NotoSansCJKjp-Regular', 400, normal, $display: swap);
```
```css
/* CSS */
@font-face {
  font-family: "NotoSansJP";
  font-style: normal;
  font-weight: 400;
  src: url("../NotoSansCJKjp-Regular.eot");
  src: url("../NotoSansCJKjp-Regular.eot?") format("embedded-opentype"),
       url("../NotoSansCJKjp-Regular.woff") format("woff"),
       url("../NotoSansCJKjp-Regular.woff2") format("woff2");
  font-display: swap;
}
```


<a name="_justify()"></a>

# _justify() ![](https://img.shields.io/badge/%2B-v0.1.5-green.svg)

文字を両端揃えにします。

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
@include _justify;
</code></pre>
    </td>
  </tr>
</table>

**Example:**

<p align="center">
  <img src="https://user-images.githubusercontent.com/35029412/57971274-cfe6b680-79c6-11e9-92ae-67477cc86e61.png" width="400">
</p>

```html
<div class="element">あのイーハトーヴォの...</div>
```
```scss
// SCSS
.element {
  @include _justify;
}
```
```css
/* CSS */
.element {
  text-align: justify;
  text-justify: inter-ideograph;
}
```


<a name="_truncate()"></a>

# _truncate() ![](https://img.shields.io/badge/%2B-v0.1.5-green.svg)

文字が横幅に収まりきらなくなった場合に省略記号を表示します。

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
@include _truncate([$line, $line-height]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$line</code></td>
    <td>Number</td>
    <td><code>1</code></td>
    <td>number of lines</td>
  </tr>
  <tr>
    <td><code>$line-height</code></td>
    <td>Number</td>
    <td><code>null</code></td>
    <td>line height without unit (if set this parameter, add fallback for browser not supported <code>-webkit-line-clamp</code> property)</td>
  </tr>
</table>

**Example 1:**

<p align="center">
  <img src="https://user-images.githubusercontent.com/35029412/57969232-f1887380-79af-11e9-8c21-a42aa07de994.png" width="400">
</p>

```html
<div class="element">あのイーハトーヴォの...</div>
```
```scss
// SCSS
.element {
  @include _truncate();
}
```
```css
/* CSS */
.element {
  white-space: nowrap;
  text-overflow: ellipsis;
  overflow: hidden;
}
```

**Example 2:**

<p align="center">
  <img src="https://user-images.githubusercontent.com/35029412/57969371-3e207e80-79b1-11e9-9d2d-fcf8aa814927.png" width="400">
</p>

```html
<div class="element">あのイーハトーヴォの...</div>
```
```scss
// SCSS
.element {
  @include _truncate(3, 1.7);
}
```
```css
/* CSS */
.element {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  max-height: 5.1em;
  line-height: 1.8;
  overflow: hidden;
}
```

変数 <code>$line-height</code> を指定すると、<code>-webkit-line-clamp</code> プロパティが実装されていないブラウザでも、変数 <code>$line</code> で指定された行数で切り取られるようにできます。ただし、省略記号 <code>...</code> は表示されません。