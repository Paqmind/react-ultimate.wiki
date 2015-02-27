# Conventions

## Style guide

* 2 spaces (node.js), 
* double quotes (clojurescript)
* semicolons
* ES6

## Names

### CRUD

* `add`: create *(most of things people create are in real world)*
* `detail`: read *(read is confusing name)*
* `edit`: update *(both are good, I still like second better)*
* `remove`: delete *(delete sounds irreversible, which the action shouldn't be)*

### Reflux Actions

* `loadMany`: load data for index page
* `loadOne`: load data for single-model page
* `add`: submit add form 
* `edit`: submit edit form 
* `remove`: submit remove form or click remove link
* ...

### Imports

Use extended module names:

**Wrong**: `import Router from "react-router"`, `let less = require("gulp-less");`<br/>
**Right**: `import ReactRouter from "react-router"`, `let gulpLess = require("gulp-less");`

It's tempting to use short names but very soon they begin to conflict with common variable names (all that gulp plugins zoo) and modules of your own application (e.g. app-router vs react-router). Trust me, you'll get this.
Be wise and consistent: use extended module names throughout all your code.