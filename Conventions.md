# Conventions

## Style guide

* 2 spaces (node.js), 
* double quotes (in line with Clojure & Elm)
* semicolons
* ES6

## Names

### CRUD

* `add`: create ("create user" sounds controversial)
* `detail`: read (read is a confusing name)
* `edit`: update as POST or PUT (full data)
* `update`: update as PATCH (partial data)
* `remove`: delete (delete sounds irreversible which the action shouldn't be)

### Actions

#### Index

* `fetchIndex`: fetch data for index page
* `loadIndex`: fetch or load cached data for index page
* `establishIndex`: accept current URL as index page (makes sense for URL bound components only)

#### Item

* `fetchItem`: fetch data for item page (edit, detail...)
* `loadItem`: fetch or load cached data for item page (edit, detail...)
* `establishItem`: accept current URL as item page (makes sense for URL bound components only)
* `addItem`: add item
* `editItem`: edit item
* `removeItem`: submit removal form or click remove link

### Imports

Use extended module names:

**Wrong**: `import Router from "react-router"`, `let less = require("gulp-less");`<br/>
**Right**: `import ReactRouter from "react-router"`, `let gulpLess = require("gulp-less");`

It's tempting to use short names but very soon they begin to conflict with common variable names (all that gulp plugins zoo) and modules of your own application (e.g. app-router vs react-router). Trust me, you'll get this.
Be wise and consistent: use extended module names throughout all your code.