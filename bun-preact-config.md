
index.jsx
```jsx
/** @jsx h */
import { h, Fragment } from "preact/compat"

export default function(){

  return (
    <Fragment>
     <div>
       <label>Hello World!</label>
     </div>
    </Fragment>
  )
}

```





dev.js
```js
import { render } from "preact-render-to-string"
import App from "./src/index.jsx"
//...
const html = render(App(),{},{pretty:true})
//...
const headers = new Headers();
headers.set('Content-Type','text/html charset=UTF-8');
return new response(html,{headers})
//...

```


package.json
```json
{
  "scripts":{
    "dev":"bun run dev.js"
  },
  "dependencies":{
    "cookie":"^0.5.0",
    "preact":"^10.10.0",
    "preact-compat":"^3.19.0",
    "react":"npm:@preact/compat",
    "react-dom":"npm:@preact/compat"
  },
  "alias":{
    "react":"preact/compat",
    "react-dom/test-utils":"preact/test-utils",
    "react-dom":"preact/compat",
    "react/jsx-dev-runtime":"preact/jsx-dev-runtime"
  }
}
```