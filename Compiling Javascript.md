### Transpile from ES2015 and minify:

```
grunt
grunt watch
```

Creates an ES5 compatible minified file at `js/dist/global.min.js`

### Just transpile from ES2015 to ES5:

```
grunt babel
```

Creates ES5 versions of `js/src/**/*.js` into `js/dist/es5/*.js`
