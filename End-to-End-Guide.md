# How to Use This Tool

## Installation
This is an end-to-end guide to configure the `nexploit-cli` environment.
## nexploit-cli
Install and configure `@neuralegion/nexploit-cli`.
```bash
$ npm i -g @neuralegion/nexploit-cli
```
For more info see [README.md](https://github.com/NeuraLegion/nexploit-cli#readme)
## nexmock
Install `@neuralegion/nexmock` (it's `fetch-mock` fork):
```bash
$ npm i --save-dev @neuralegion/nexmock
```
Change `fetch-mock` import  to `@neuralegion/nexmock`:
```javascript
const fetchMock = require('@neuralegion/nexmock');
```
See code [example](https://github.com/NeuraLegion/nexmock/tree/master/example)
## karma or mocha
Install and configure either of the following reporters:
* [karma-nexmock-reporter](https://www.npmjs.com/package/@neuralegion/karma-nexmock-reporter)
* [mocha-nexmock-reporter](https://www.npmjs.com/package/@neuralegion/mocha-nexmock-reporter)
### karma-nexmock-reporter
Install `@neuralegion/karma-nexmock-reporter`:
```bash
$ npm i --save-dev @neuralegion/karma-nexmock-reporter
```
Configure `karma`:
```js
module.exports = (config) => config.set({
    reporters: ['nexmock'],
    plugins: [
      '@neuralegion/karma-nexmock-reporter'
    ],
    nexmock: {
      path: "./.nexmock"
    }
});
```
See details in [karma-nexmock-reporter](https://github.com/NeuraLegion/karma-nexmock-reporter#readme)
### mocha-nexmock-reporter
Install `@neuralegion/mocha-nexmock-reporter`:
```bash
$ npm i --save-dev @neuralegion/mocha-nexmock-reporter
```
Configure `mocha`:
```js
module.exports = {
    reporter: '@neuralegion/mocha-nexmock-reporter',
    reporterOptions: {
      path: "./.nexmock"
    }
};
```
or
```bash
mocha --reporter @neuralegion/mocha-nexmock-reporter --reporter-options path=./.nexmock
```
See details in [mocha-nexmock-reporter](https://github.com/NeuraLegion/mocha-nexmock-reporter#readme)
# Troubleshooting
 When using 'nexploit-cli' with nodejs based testing, use the following tools for debugging information:
* [node-fetch](https://www.npmjs.com/package/node-fetch) - the implementation of [fetch](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch). Also provides a better implementation of [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
* [form-data](https://www.npmjs.com/package/@neuralegion/form-data) - the implementation of [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
* If for some reason you can't use `Blob` or `File`, you must implement a `Readable` stream like this:
    ```javascript
    const file = new Readable({
        readable: true,
        read(size) {
            // ...
        }
    });

    Object.assign(file, {
	name: 'index.html',
	type: 'application/x-moz-file',
	size: 2
    });
    
    file.push('<a id="a"><b id="b">hey!</b></a>');
    file.push(null);
    ```

