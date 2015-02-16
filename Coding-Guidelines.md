This page gathers a bunch of coding guidelines that every contributor should be aware of.

* Read it carefully before any contribution
* Update it as you take some decision about coding convention or when you see recurrent issues about coding style.

***

# General
## 1. Tools 
### Beautifier *(CSS || HTML || JS)*
Make your code more readable. You can automatise it with Beautifier.
Online tool : [https://github.com/beautify-web/js-beautify](https://github.com/beautify-web/js-beautify)

### Lint *(JS)*
Check your JS file before any commit with **Lint**. <br>
Online tool : [https://github.com/douglascrockford/JSLint](https://github.com/douglascrockford/JSLint)

# Languages 

## 1. CSS
#### Whitespace

* Use 4 spaces (2 defaults tabs).
* No blank line, each line contains code.

```
/* good */
html,
body {
∙∙∙∙width: 100%;
}
.hello {
∙∙∙∙height: 100%;
}
```

## 2. HTML
#### Whitespace

Use 4 spaces (2 defaults tabs).

## 3. JavaScript

#### Whitespace

* Use 4 spaces (2 defaults tabs).

```
/* good */
function() {
∙∙∙∙var hello;
}
```

#### Black boxes

We use [Black Box Driven Development](https://hacks.mozilla.org/2014/08/black-box-driven-development-in-javascript/).

#### File names

Code is splitted into many javascript files. Each Black Box is contained in a single file, whose name is Black Box' name and begins with a capital letter.