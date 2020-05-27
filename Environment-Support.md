## Currently

`zeit-ui/react` support these modern browsers:

| <img src="https://user-images.githubusercontent.com/11304944/83020879-c07b5e00-a05b-11ea-8464-e73952991980.png" alt="IE / Edge" width="24px" height="24px" /><br>Edge | <img src="https://user-images.githubusercontent.com/11304944/83020994-e7399480-a05b-11ea-8bb0-d683560f9b9c.png" alt="Firefox" width="24px" height="24px" /><br>Firefox | <img src="https://user-images.githubusercontent.com/11304944/83021038-f7517400-a05b-11ea-8dc4-6962143b1aa6.png" alt="Chrome" width="24px" height="24px" /><br>Chrome | <img src="https://user-images.githubusercontent.com/11304944/83021094-089a8080-a05c-11ea-91e2-58c42bb90333.png" alt="Safari" width="24px" height="24px" /><br>Safari |
| --- | --- | --- | --- |
| last 2 versions | last 2 versions | last 2 versions | last 2 versions |

<br/>

## IE 11

If you need to support IE11, you have the following options:

### 1. using [Babel](https://babeljs.io/) for transpilation, Babel config for reference:

```js
{
  "presets": [
    ["@babel/presets-env", {
      "targets": {
        "browsers": {
          "ie": "11"
        }
      },
    }]
  ]
}
```

### 2. Add [babel-polyfill](https://babeljs.io/docs/en/babel-polyfill/) manually.

### 3. Add [core-js](https://github.com/zloirock/core-js) manually.


<br/>

## About

This page is public and everyone can edit it, if you have a better vier of compatibility, you can edit this page now.

<br/>

## Credits

Thanks to @PaulPCIO .




