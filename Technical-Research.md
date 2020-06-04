# Technical Research

Before getting started with making the actual feature in code. I need to know what kinds of technologies I’m going to use. I need to know which package I'm going to use, and why. I'm going to discuss the following topics:
- Template Engines
- Linters
- Other (packages)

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

---

## Linters
First of. What are linters? A linter is a tool that checks your code for syntax errors, styling errors, etc. A linter is most useful in a group project, in which multiple people write code. The problem with multiple people writing code in one project is that the code style won't always match and look consistent. This is where you want to use a linter, this way you can enforce a certain code style for everyone in that project. 

It works by defining a set of rules in a configuration files (usually in the form of a dot file). In this file you can specify things like: what kind of quotes to use for strings, or have much indentation. 

The linters I'm going to research are:
- ESLint
- JSHint

ESLint and JSLint are both highly configurable linters. They both have an extensive documentation. But there can only be one winner. 

### ESLint 
ESLint is the most popular linter. When you look up "best linter", ESLint is pretty much always number one. You can configure pretty much everything (even the error types ["warning", "error"]). ESLint also has great support for ES6, so you can keep writing modern code without any problems.

To get started, you need to install it using NPM. And then you need to setup a configuration file (or not depending on if you have it installed on VSCode as an extension). You can easily do this using `npx eslint --init`, which asks you a bunch of questions, like what kind of quotes to use, indentation with spaces or tabs, etc. 

**Pro(s)**
- Great ES6 support
- Lots of examples online
- Everything is configurable
- Good error messages
- Easy installation and configuration (`npx eslint --init`)

**Con(s)**
- Hard to read documentation

--- 

### JSHint
JSHint is the second most popular linter. Just like with ESLint, JSHint checks your code and displays errors based on rules set in the configuration file. Unlike ESLint you need to setup the configuration file yourself, you don't have a fancy script like `npx eslint --init` for JSHint.

**Pro(s)**
- Good documentation

**Con(s)**
- Error messages not as clear as ESLint

---

### My Pick
To be honest, it doesn't really matter that much which one I'm going to pick for this project (because it's an individual project). 

I pick ESLint. ESLint is the most popular linter out there, which means there are lots of examples and tutorials. You have lots of configuration options (even for error types). Good support for ES6 and you get better error messages than JSHint, which makes it easier to debug. 

---

## Other
There are lots of packages available on NPM, and also lots of extensions on VSCode. Here are two tools / packages I'm going to use.

**Nodemon**
Nodemon is handy developer dependency when you're using express. When you change something in the code, nodemon will see that change and restart the server for you. This way you don't have to constantly run `node app.js`

**prettier**
Prettier is a code formatter. You can install it as a VSCode extension or as a package using [NPM](https://www.npmjs.com/package/prettier). Prettier can also work well with ESLint ...  if you set it up in a way that it doesn't conflict.

