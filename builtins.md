# Built-in modules

These path can be imported/required from user programs in virtual file system.

Example: [Run in codepen](https://codepen.io/hoge1e3/pen/pvbbJpe?editors=1010)
~~~js
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
await pNode.boot({
    fstab: [{mountPoint:"/tmp/",fsType:"ram"},],
});
const fs=await pNode.importModule("node:fs");
fs.writeFileSync("/tmp/package.json",JSON.stringify({
    main:"index.js",
    type:"module"
}));
fs.writeFileSync("/tmp/index.js",`
// "fs" (or "node:fs") can be used from user program.
import * as fs from "fs";
document.querySelector("#content").value=fs.readFileSync("/tmp/index.js","utf8");
`);
await pNode.importModule("/tmp/");
~~~
 
## petit-node submodules
- `"pnode:main"`: petit-node itself.
- `"pnode:dev"`: [device manager](dev)

## Utility modules
[note] These modules are provided as long as petit-node itself depending these libraries, it may be removed on further version up
- `"pnode:jszip"`: JSZip,
- `"pnode:espree"`: espree,

## node.js compatible libraries or polyfills

- fs
- os
- path
- process
- buffer
- assert
- util
- url
- querystring
- vm
- constants
- stream
- module