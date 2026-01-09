# Device manager 

Device manager mainly used to mount filesystems.

## Methods
Device manager can be get using `getDeviceManager`
~~~js
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
await pNode.init();
const dev=pNode.getDeviceManager()
~~~
- `dev.mount(mountPoint: string, fsType: string, options:any={}):Promise<void>`
   - mounts Filesystem
      - `mountPoint` mountPoint path in string
      - `fsType` File system type, see below.
      - `options` other options, dependes on `fsType`
   - returns Promise that resolves on mount.
   - Instead of call `mount`, You can set [fstab](fstab) on boot.
- `dev.unmount(mountPoint:string):Promise<boolean>`
   - Unmounts Filesystem from `mountPoint`
   - Returns Promise of `true` if unmount successfully, otherwise (The specified `mountPoint` in not a mount point) returns `false`  
- `dev.df(): FileSystem[]`
- `dev.loadFstab(): Promise<void>`

## Supoorted filesystems

- localStorage( fsType:"localStorage" )
   - Files are stored in localStorage
   - File content is preserved when browser is reloaded
   - There is size limit in almost browsers(about 5MB).
   - Supports synchronous access
- ram disk (fsType:"ram" )
   - Files are stored in Memory
   - File content is NOT preserved when browser is reloaded
   - There is no size limit (Except limitations OS/Device).
   - Supports synchronous access
- IndexedDB (fsType: "idb" )
   - Files are stored in IndexedDB
   - File content is preserved when browser is reloaded
   - There is no size limit (Except limitations OS/Device/Storage).
   - Originally, IndexeDB not Supports synchronous access. But node.js fs library should allow synchronous access like `fs.readFileSync`, The filesystem load all contents to memory on mount, See options of IndexedDB

## Options for IndexedDB

- when `fsType` is `idb`, the following options field should/may be specified
  - `dbName` Required. Database name. 
  - `lazy` lazy level.
    - 0: Eagar mount. Load all contents into memory to ensure synchronous access(like fs.readFileSync). 
        - The return value of `mount` resolves after load complete, if the contents is large it takes a time
    - 1: Load all contents, but The return value of `mount` resolves immediately before all content is loaded
    - 2: Do not load all contents until first access of the mountPoint(or its subdirectories)
    - If lazy level is 1 or 2 and loading is not completed, the synchronous access failed with exceptions. 
       - The thrown exception object contains `retryPromise` field that resolves on load complete.
       - The asynchronous access like `fs.promises.readFile` automatically wait for load complete.

### Example of "lazy" mount
~~~js
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
await pNode.init();
const dev=pNode.getDeviceManager();
await dev.mount("/idb", "idb", {dbName: "my-idb",lazy:2});
// Lazy mount: /idb is not yet loaded from my-idb
const fs=await pNode.importModule("fs");
try {
    fs.existsSync("/idb/test.txt");
} catch(e) {
    // Throws exections on first access
    console.error(e);
    // Wait for mount complete
    await e.retryPromise;
}
// Now /idb/ is availabe!
if(!fs.existsSync("/idb/test.txt")) {
    fs.writeFileSync("/idb/test.txt","0");
}
let count=Number(fs.readFileSync("/idb/test.txt","utf-8"));
console.log(count);count++;
fs.writeFileSync("/idb/test.txt",count+"");
document.body.innerHTML=count;
~~~

This is much smarter. Using `fs.promises`:
~~~js
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
await pNode.init();
const dev=pNode.getDeviceManager();
await dev.mount("/idb", "idb", {dbName: "my-idb",lazy:2});
console.log("Mounted idb");
const fs=await pNode.importModule("fs");
let count;
try {
    count=await fs.promises.readFile("/idb/test.txt");
} catch(e) {
    count=0;
}
console.log(count);count++;
await fs.promises.writeFile("/idb/test.txt",count+"");
document.body.innerHTML=count;
~~~