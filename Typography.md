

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
  max-width: 300px;
  @include _truncate();
}
```
```css
/* CSS */
.element {
  max-width: 300px;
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
  max-width: 300px;
  @include _truncate(3, 1.7);
}
```
```css
/* CSS */
.element {
  max-width: 300px;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  max-height: 5.1em;
  line-height: 1.8;
  overflow: hidden;
}
```

変数 <code>$line-height</code> を指定すると、<code>-webkit-line-clamp</code> プロパティが実装されていないブラウザでも、変数 <code>$line</code> で指定された行数で切り取られるようにできます。ただし、省略記号 <code>...</code> は表示されません。