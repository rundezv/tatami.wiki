- [_transition()](#_transition())


<a name="_transition()"></a>

<code>transition</code> プロパティの一括指定をします。

# _transition() ![](https://img.shields.io/badge/%2B-v0.1.5-green.svg)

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
@include _transition([$transitions...]);
</code></pre>
    </td>
  </tr>
  <tr>
    <td><code>$transitions...</code></td>
    <td>List</td>
    <td><code>$_transition</code></td>
    <td>transition</td>
  </tr>
</table>

**Example 1:**

```scss
// SCSS
.element {
  @include _transition();
}
```
```css
/* CSS */
.element {
  transition: 0.3s;
}
@media screen and (prefers-reduced-motion: reduce) {
  .element {
    transition: none;
  }
}
```

引数を指定しない場合は、変数 `$_transition` に指定されたデフォルト値が使われます。

**Example 2:**

```scss
// SCSS
.element {
  @include _transition(color .3s, background-color .2s linear);
}
```
```css
/* CSS */
.element {
  transition: color 0.3s, background-color 0.2s linear;
}
@media screen and (prefers-reduced-motion: reduce) {
  .element {
    transition: none;
  }
}
```