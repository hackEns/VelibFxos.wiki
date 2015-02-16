This page gathers a bunch of coding guidelines that every contributor should be aware of.

* Read it carefully before any contribution
* Update it as you take some decision about coding convention or when you see recurrent issues about coding style.

***

Tools
-----

### Beautifier *(CSS, HTML, JS)*
Make your code more readable. You can automatise it with Beautifier.
Online tool : [https://github.com/beautify-web/js-beautify](https://github.com/beautify-web/js-beautify)


### Lint *(JS)*
Check your JS file before any commit with **Lint**. <br>
Online tool : [https://github.com/douglascrockford/JSLint](https://github.com/douglascrockford/JSLint)



Code
----

### White spaces
Use 4 spaces.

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

### JavaScript

#### Black boxes

We use [Black Box Driven Development](https://hacks.mozilla.org/2014/08/black-box-driven-development-in-javascript/).

#### File names

Code is splitted into many javascript files. Each Black Box is contained in a single file, whose name is Black Box' name and begins with a capital letter. Other JS files begins with a small letter.