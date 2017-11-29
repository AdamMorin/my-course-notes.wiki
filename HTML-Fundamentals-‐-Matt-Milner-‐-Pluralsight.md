HTML markup is the heart of any web application and this course will teach you the fundamentals of HTML regardless of the tool you use to author it. You will learn how to properly define your HTML markup and follow the standards, how to create lists, tables, and images, and all about text elements. Along the way you will also be show what NOT to do in your HTML. _(Released 18 May 2012)_

https://app.pluralsight.com/library/courses/html-fundamentals/table-of-contents

***

## HTML Fundamentals Introduction

> And what the base element allows you to do is provide a base address for all relative links or relative URIs within the page.

```html
<base href="http://www.pluralsight.com/" />
```

http://validator.w3.org/

## HTML Text

```html
    <pre>
    This is a haiku
A boring haiku for you
    This is a haiku
    </pre>

<hr />

<abbr title="Internet Explorer">IE</abbr>

<blockquote cite="http://www.w3.org">
  The World Wide Web
</blockquote>
```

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

## HTML Links

Relative links with one dot
> the dot in the path indicates that we want to start in the current directory

```html
<a href=".\content\text.html">Text elements</a>
```

Head base element

> If you specify the base element any relative paths are going to be relative to that base URI.

## HTML Tables

```html
<table>
  <caption></caption>
  <thead>
    <tr>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td></td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td></td>
    </tr>
  </tfoot>
</table>
```

## HTML Images and Objects

> We are, however, going to have some issues with images that we want to be aware of in terms of image sizes, both in terms of the visual size or the layout on the page, as well as the size of the file.