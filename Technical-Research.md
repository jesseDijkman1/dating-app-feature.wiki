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
**Inserting data**
```handlebars
<p>{{ content }}</p>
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

**Pro(s)**
- Standard syntax highlighting in VScode

---