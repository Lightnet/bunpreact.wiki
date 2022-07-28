# Bun API:

```js
import {} from "bun"
import { Database } from "bun:sqlite";
import {} from "bun:ffi";
import { __require as require } from "bun:wrap";
```
Node API
```js
import fs,{} from "node:fs"
import path,{} from "node:path"
import crypto,{ randomUUID } from 'crypto';
import crypto,{ randomUUID } from 'node:crypto';
```
https://developer.mozilla.org/en-US/docs/Web/API/Crypto

Note some functions are not added.
```js
fs.watch()//not add
import child_process from "child_process" // null
```
Not added current version 0.1.4


https://github.com/oven-sh/bun#bunwrite--optimizing-io

```js
import { 
file, 
serve,
write,
hash,//?
md5,//?
} from "Bun"
```

```js
import { __require as require } from "bun:wrap";
```

```js
import { 
Database 
} from "bun:sqlite";
```
```js
import { 
dlopen, 
FFIType, 
suffix,
CFunction,
linkSymbols,
ptr,
toArrayBuffer,

} from "bun:ffi";
```

# Bun Runtime
 The Bun http server is base on mozilla developer API or web kit format for browser API and Node API. By using the browser api format for fetch function standard api for web server to keep it simple. As well some pros and cons depend on the coding. Due to it plain text by default or file type download by default for server when access url page. As development mode has to set up the html document loading content. Example {"Content-Type":"text/html"}.

Note not all browser support some api functions.

## List:
- https://developer.mozilla.org/en-US/docs/Web/API/Request
- https://developer.mozilla.org/en-US/docs/Web/API/Headers
- https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API

```
Browser Client > localhost address

Bun Web Server > request
- type of request data filter out url type method
- Process (request, content, headers)
- return to response (content, header, status)

Browser get the content and the header format data.
```

## http Serve
```js
export default {
  port: 3000,
  fetch(request: Request) {
    return new Response("Hello World");
  },
};
```

```js
export default {
  port: 3000,
  fetch(request: Request) {
    return new Response("Hello World");
  },
  // this is called when fetch() throws or rejects
  //   error(err: Error) {
  //   },
  // this boolean enables the bun's default error handler
  // sometime after the initial release, it will auto reload as well
  development: process.env.NODE_ENV !== "production",
  //hostname: "localhost", // defaults to 0.0.0.0
};
```
Can be found in https://github.com/oven-sh/bun/blob/main/examples/html-rewriter.ts


```js
const blob = Bun.file("input.txt");
const headers = new Headers();
headers.append('Content-Type', 'text/html');
return new Response(blob,{headers} )//by default it download file need to set content type
```

## file to http url
```js
export default {
  port: 3000,
  fetch(request: Request) {
    const blob = Bun.file("input.txt");
    const headers = new Headers();
    headers.append('Content-Type', 'text/html');
    return new Response(blob,{headers} )//by default it download file need to set content type
  },
};
```
# Bun Src API
- https://github.com/oven-sh/bun/blob/main/bench/cat/bun.js
- https://github.com/oven-sh/bun/blob/main/bench/ffi/bun.js
- https://github.com/oven-sh/bun/blob/main/bench/gzip/bun.js
- https://github.com/oven-sh/bun/blob/main/bench/copyfile/bun.js
- https://github.com/oven-sh/bun/blob/main/bench/cat/bun.js
- 
- 
- 