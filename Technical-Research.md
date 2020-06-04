# Technical Research

Before getting started with making the actual feature in code. I need to know what kinds of technologies I’m going to use. I need to know which package I'm going to use, and why. I'm going to research the following topics:
- Template Engines
- Linters
- Code Formatters
- (Other)

---

## Template Engines
When you start an express project in which you're going to dynamically render HTML with data, you will use a template engine. There are a bunch of template engines you can use, each with their own advantages. 

The template engines I will research are:
- Handlebars
- Pug
- EJS

### Handlebars
Handlebars is a fast and also easy template engine to learn. Handlebars is a front-end template engine, that uses curly brackets for inserting data `{{ data }}`. Because I'm not going to use front-end templating, I'm going to look into `[express-handlebars](https://www.npmjs.com/package/express-handlebars)`, but will refer to it as 'Handlebars'.

Handlebars is basically HTML with 'Handlebars {{}}' for inserting certain data in certain places. 

#### Syntax 
**Data interpolation/(injection)**
```handlebars
<p>{{ data }}</p>
<p>{{ data.key }}</p>
```

**If statements**
```handlebars
{{#if condition}}
  <h1>Hello World</h1>
{{/if}}
```

**Iteration**
```handlebars
<ul>
  {{#each array}}
    <!-- To access the iterated value, you use this -->
    <li>{{ this }}</li>
  {{/each}}
</ul>
```

**Pro(s)**
- Easy to learn
- Built-in layout functionality
- HTML syntax (familiar)
- Standard syntax highlighting in VScode

**Con(s)
- HTML syntax (Can get cluttered)

---

### Pug
Pug (or Jade) is a clean and whitespace sensitive template engine. Pug was designed specifically for Node.js and inspired by [Haml](http://haml.info/) (a template engine for Ruby). The syntax of Pug is clean and short, which could improve on the overall development speed. Unlike Handlebars Pug doesn't use HTML syntax, which makes it so clean; but also harder to learn.

#### Syntax 
The overall syntax of Pug is very different from the other template engines. A simple Pug template would look like this:

```pug
doctype html
html(lang='en')
 head
   title Hello, World!
 body
   h1 Hello, World!
   div.remark
     p Pug rocks!
```

Which translates to this:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Hello, World!</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <div class="remark">
      <p>Pug rocks!!</p>
    </div>
  </body>
</html>
```

**Data interpolation/(injection)**
```pug
- const planet = "World"
p Hello #{planet}
```
Translates to:
```html
<p>Hello World</p>
```

**If statements**
```pug
if conditionTrue
  p Hello World
else
  p Goodbye World
```

**Iteration**
```pug
- const array = [1, 2, 3]
ul
  each item in array
    li= item
```
Translates to:
```html
<ul>
  <li>1</li>
  <li>2</li>
  <li>3</li>
</ul>
```

**Pro(s)**
- Standard syntax highlighting in VScode
- Clean syntax

**Con(s)**
- Whitespace sensitive. (If you don't do this correctly, you're HTML won't be nested in the right way)
- Harder to learn because of its unique syntax

---

### EJS
EJS or “Embedded JavaScript Templates” is an easy to learn template engine based on JavaScript (syntax). If you have experience with JavaScript, then EJS will be easy for you to learn.

#### Syntax

**Data interpolation/(injection)**
```ejs
<p><%= data %></p>
<p><%= data.key %></p>
```

**If statements**
```ejs
<% if (condition == true) { %>
  <p>Hello World</p>
<% } %>
```

**Iteration**
```ejs
<!-- You can use ES6!!! -->
<% array.forEach(value => { %>
  <p><%= value %></p>
<% }) %>
```

**Pro(s)**
- Extremely easy to learn
- Widely used (lots of documentation)

**Con(s)**
- No standard syntax highlighting in VScode
- No built in layout function

---

### My Pick
For this project I'm going to use EJS. I picked EJS because it's easy to write and understand, and I already have some experience with it. Alongside EJS I'm going to use a package for layouts, package: `[express-ejs-layouts](https://www.npmjs.com/package/express-ejs-layouts)`.

