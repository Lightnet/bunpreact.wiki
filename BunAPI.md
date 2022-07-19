Bun

https://developer.mozilla.org/en-US/docs/Web/API/Headers
```js
const blob = Bun.file("input.txt");
const headers = new Headers();
headers.append('Content-Type', 'text/html');
return new Response(blob,{headers} )//by default it download file need to set content type
```