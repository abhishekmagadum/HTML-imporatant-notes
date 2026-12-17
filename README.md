# HTML Important Notes

## Questions and Answers

### 1. What does HTML stand for?

HTML stands for **HyperText Markup Language**. It is used to structure content on a web page.

### 2. What is the purpose of `<!DOCTYPE html>`?

It tells the browser that the document uses HTML5.

### 3. What is the basic structure of an HTML document?

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Page Title</title>
  </head>
  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

### 4. What is the difference between `<head>` and `<body>`?

- `<head>` contains metadata, title, styles, and scripts that are not primary visible page content.
- `<body>` contains the visible content displayed in the browser.

### 5. What tag is used to create the largest heading?

The `<h1>` tag creates the largest and most important heading.

```html
<h1>Main Heading</h1>
```

### 6. What tag is used to create a paragraph?

The `<p>` tag is used to create a paragraph.

```html
<p>This is a paragraph.</p>
```

### 7. How do you create a hyperlink?

Use the `<a>` tag and its `href` attribute.

```html
<a href="https://example.com">Visit Example</a>
```

### 8. How do you display an image?

Use the `<img>` tag with `src` and `alt` attributes.

```html
<img src="photo.jpg" alt="A description of the photo">
```

### 9. What is the difference between `<ul>` and `<ol>`?

- `<ul>` creates an unordered or bulleted list.
- `<ol>` creates an ordered or numbered list.

```html
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

<ol>
  <li>First</li>
  <li>Second</li>
</ol>
```

### 10. What is an HTML element?

An HTML element includes a start tag, content, and an end tag.

```html
<p>This is an HTML element.</p>
```

### 11. What is an HTML attribute?

An attribute provides additional information about an HTML element. Attributes are written inside the opening tag.

```html
<a href="https://example.com" target="_blank">Example</a>
```

### 12. What is the difference between `id` and `class`?

- `id` uniquely identifies one element.
- `class` identifies one or more elements that share a style or purpose.

```html
<h1 id="main-title">Title</h1>
<p class="highlight">Highlighted text</p>
```

### 13. What are semantic HTML elements?

Semantic elements describe the meaning of their content. Examples include `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`.

### 14. What is the purpose of the `<main>` tag?

The `<main>` tag identifies the primary content of a page. It should usually appear only once.

### 15. How do you create a table?

Use `<table>`, `<tr>`, `<th>`, and `<td>` tags.

```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Rahul</td>
    <td>20</td>
  </tr>
</table>
```

### 16. How do you create an HTML form?

Use the `<form>` tag and place labels, input fields, and a submit button inside it.

```html
<form action="/submit" method="post">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required>
  <button type="submit">Submit</button>
</form>
```

### 17. What is the purpose of the `for` attribute in `<label>`?

It connects the label to an input using the input's `id`, making form controls easier to use and improving accessibility.

### 18. What is the purpose of the `alt` attribute?

The `alt` attribute describes an image. It is shown if the image cannot load and is read by screen readers.

### 19. What is the `<div>` tag?

`<div>` is a block-level container used to group HTML elements.

### 20. What is the `<span>` tag?

`<span>` is an inline container used to style or select part of text or inline content.

### 21. What is the difference between block and inline elements?

- Block elements start on a new line and usually occupy the full available width.
- Inline elements stay in the same line and occupy only as much width as their content.

### 22. Which HTML tag creates a line break?

The `<br>` tag creates a line break.

```html
First line<br>
Second line
```

### 23. Which HTML tag creates a horizontal rule?

The `<hr>` tag creates a horizontal line.

### 24. What is metadata in HTML?

Metadata is information about the page that is placed inside `<head>`. It includes character set, viewport settings, description, author, and page title.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### 25. Why is the viewport meta tag important?

It helps web pages display correctly on mobile devices by setting the page width to the device width.

### 26. What is a self-closing HTML tag?

A tag that does not wrap content and does not require a separate closing tag is called a void or self-closing-style tag.

Examples: `<img>`, `<br>`, `<hr>`, and `<meta>`.

### 27. What is HTML nesting?

HTML nesting means placing elements inside other elements. Nested elements must be closed in the correct order.

```html
<div>
  <p>This is nested inside a div.</p>
</div>
```

### 28. What is the difference between HTML and HTML5?

HTML5 is the current major version of HTML. It adds semantic elements, audio and video support, canvas, form improvements, and better application APIs.

### 29. What is the difference between HTML and CSS?

- HTML defines the structure and content of a page.
- CSS defines its design, layout, and presentation.

### 30. What is an HTML comment?

An HTML comment explains code without displaying the text in the browser.

```html
<!-- This is an HTML comment -->
```

## Quick Reference

| Tag | Description |
| --- | --- |
| `<html>` | Root element of an HTML page |
| `<head>` | Page metadata and resources |
| `<body>` | Visible page content |
| `<h1>` to `<h6>` | Headings |
| `<p>` | Paragraph |
| `<a>` | Link |
| `<img>` | Image |
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |
| `<table>` | Table |
| `<form>` | Form container |
| `<input>` | Form input field |
| `<button>` | Clickable button |
| `<div>` | Block container |
| `<span>` | Inline container |