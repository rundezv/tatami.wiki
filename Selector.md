- [_hack()](#_hack())
- [_media()](#_media())


<a name="_hack()"></a>

# _hack() ![](https://img.shields.io/badge/%2B-v0.1.1-green.svg) ![](https://img.shields.io/badge/%E2%86%BB-v0.1.3-yellow.svg)

CSS ハックを使って、特定のブラウザのバージョンのみに CSS を適用します。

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
@include _hack($target);
</code></pre>
    </td>
  </tr>
  <tr>
    <td valign="top" rowspan="5"><code>$target</code></td>
    <td valign="top" rowspan="5">String</td>
    <td valign="top" rowspan="5">-</td>
    <td colspan="2">browser version</td>
  </tr>
  <tr>
    <td><code>ie9</code></td>
    <td>only IE9</td>
  </tr>
  <tr>
    <td><code>ie10</code></td>
    <td>only IE10</td>
  </tr>
  <tr>
    <td><code>ie11</code></td>
    <td>only IE11</td>
  </tr>
  <tr>
    <td><code>edge</code></td>
    <td>all versions of Edge</td>
  </tr>
</table>

**Example:**

```scss
// SCSS
.element {
  @include _hack(ie11) {
    font-size: 2em;
  }
}
```
```css
/* CSS */
_:-ms-fullscreen, :root .element {
  font-size: 2em;
}
```


<a name="_media()"></a>

# _media() ![](https://img.shields.io/badge/%2B-v0.1.4-green.svg)

## Basic usage

引数に `px` または `em` 値の配列を指定すると、よく使うメディアクエリを作成できます。

**Example 1:**

```scss
// SCSS
.element {
  @include _media-up(768px) { ... }
  @include _media-up(768px 1024px) { ... }
}
```
```css
/* CSS */
@media (min-width: 48em) {
  .element { ... }  /* 768px以上 */
}
@media (min-width: 48em) and (max-width: 64em) {
  .element { ... }  /* 768px以上1024px以下 */
}
```

`_media-up()` 関数はモバイルファースト記法で作成します。

**Example 2:**

```scss
// SCSS
.element {
  @include _media-down(768px) { ... }
  @include _media-down(768px 1024px) { ... }
}
```
```css
/* CSS */
@media (max-width: 48em) {
  .element { ... }  /* 768px以下 */
}
@media (min-width: 48em) and (max-width: 64em) {
  .element { ... }  /* 768px以上1024px以下 */
}
```

`_media-down()` 関数はデスクトップファースト記法で作成します。

**Example 3:**

```scss
// SCSS
.element {
  @include _media-up-than(768px) { ... }
  @include _media-up-than(768px 1024px) { ... }
}
```
```css
/* CSS */
@media (min-width: 48.0011em) {
  .element { ... }  /* 768pxより大きい */
}
@media (min-width: 48.0011em) and (max-width: 64em) {
  .element { ... }  /* 768pxより大きく1024px以下 */
}
```

`_media-up-than()` 関数は「より大きい」をモバイルファースト記法で作成します。

**Example 4:**

```scss
// SCSS
.element {
  @include _media-down-than(768px) { ... }
  @include _media-down-than(768px 1024px) { ... }
}
```
```css
/* CSS */
@media (max-width: 47.9989em) {
  .element { ... }  /* 768px未満 */
}
@media (min-width: 48em) and (max-width: 63.9989em) {
  .element { ... }  /* 768px以上1024px未満 */
}
```

`_media-down-than()` 関数は「より小さい」をデスクトップファースト記法で作成します。

**Example 5:**

```scss
// SCSS
.element {
  @include _media(768px) { ... }
  @include _media(768px 1024px) { ... }
  @include _media-than(768px) { ... }
  @include _media-than(768px 1024px) { ... }
}
```
```css
/* CSS */
@media (min-width: 48em) {
  .element { ... }  /* 768px以上 */
}
@media (min-width: 48em) and (max-width: 64em) {
  .element { ... }  /* 768px以上1024px以下 */
}
@media (max-width: 47.9989em) {
  .element { ... }  /* 768px未満 */
}
@media (min-width: 48em) and (max-width: 63.9989em) {
  .element { ... }  /* 768px以上1024px未満 */
}
```

また、短縮記法として `_media()` と `_media-than()` 関数があります。変数 `$_media-mobile-first` の値が `true` （初期値）のとき、`_media()` 関数は内部で `_media-up()` 関数が呼び出され、`_media-than()` 関数では内部で `_media-down-than()` 関数が呼び出されるようになっています。変数 `$_media-mobile-first` の値が `false` のときはそれぞれ `_media-down()` と `_media-up-than()` 関数が呼び出されます。


## Media type

第1引数にメディアタイプ、第2引数に `px` または `em` 値の配列を指定できます。

**Example 6:**

```scss
// SCSS
.element {
  @include _media(screen 768px) { ... }
  @include _media('not screen' 768px 1024px) { ... }
}
```
```css
/* CSS */
@media screen and (min-width: 48em) {
  .element { ... }
}
@media not screen and (min-width: 48em) and (max-width: 64em) {
  .element { ... }
}
```

`not` 演算子を使う場合は `not screen` のように記述すると配列として解釈されてしまうため、`'not screen'` というように引用符で囲みます。


## Advanced usage

スペース区切りでメディアタイプやメディア特性を指定できます。

**Example 7:**

```scss
// SCSS
.element {
  @include _media(screen (resolution) (min-width: 768px)) { ... }
  @include _media((min-width: 768px), print (max-height: 100px)) { ... }
}
```
```css
/* CSS */
@media screen and (resolution) and (min-width: 48em) {
  .element { ... }
}
@media (min-width: 48em), print and (max-height: 6.25em) {
  .element { ... }
}
```

カンマ区切りで指定することで、「または」の条件を作成できます。