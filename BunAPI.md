# Bun Runtime
 The http serve is base on browser api format from mozilla developer api. The code is simplified for match like browser api. 

 When handle page some of the page content type must be set. Due to it plain text by default or file type download by default. As dev has some way to custom the output.

# Bun runtime http server:
 How does bun work. It been coded to act like fetch function by web api browser format. To keep it simple. When the user request access to web site. By default it send out the headers and contents from your client data to the server.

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