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
 The Bun http serve is base on nodejs and web kit that similar to browser api format from mozilla developer api.

 When handle address page content types must be set. Due to it plain text by default or file type download by default. As development mode has to set up the html document loading content. Example {"Content-Type":"text/html"}.

```
Browser Client > localhost address

Bun Web Server > request
- type of request data filter out url type method
- Process (request, content, headers)
- return to response (content, header, status)

Browser get the content and the header format data.
```

# Bun runtime http server:
 How does bun work. There are helper functions call for basic developer code access to develop. It been coded to act like fetch function by web api browser format. To keep it simple. When the user request access to web site. By default it send out the headers and contents from your client data to the server.

It will process information by example default page data request and response to sending data to user browser client by html format if set.



## List:
https://developer.mozilla.org/en-US/docs/Web/API/Request
https://developer.mozilla.org/en-US/docs/Web/API/Headers

## http Serve

```js
export default {
  port: 3000,
  fetch(request: Request) {
    return new Response("Hello World");
  },
};
```

https://developer.mozilla.org/en-US/docs/Web/API/Headers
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