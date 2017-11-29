## HTML Lists

* Unordered lists
* Ordered lists
* Definition lists

#### Nested lists:

```html
<li>Have fun
  <ul>
    <li>creating documents</li>
    <li>creating memories</li>
  </ul>
</li>
```

#### List bullet and numbering style:

```css
UL.disc {list-style-type:disc}
```

#### Start and value

Deprecated in HTML4, but reintroduced in HTML5.

```html
<ol start="5">
  <li value="6">Unordered lists</li>
  <li>Ordered lists</li>
</ol>
```