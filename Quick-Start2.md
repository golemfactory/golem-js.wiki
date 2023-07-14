
```
$ npm init
...

$ npm i --save-dev @golem-sdk/rest-server

...
$ npx rest-server start
$ npx rest-server check

```


in package.json

```js
{
// ....
 "scripts": {
    "golem:start": "rest-server start",
    "app:run": "node main.mjs",
  }
// ...
}
```

in main.js

```
...
```

```
$ npm run golem:start
$ npm run app:run
```


