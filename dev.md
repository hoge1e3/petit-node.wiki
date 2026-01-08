# Device manager 

Device manager mainly used to mount filesystems.

## Methods
Device manager can be get using `getDeviceManager`
~~~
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
- `dev.unmount(mountPoint:string):Promise<boolean>`
   - Unmounts Filesystem from `mountPoint`
   - Returns Promise of `true` if unmount successfully, otherwise (The specified `mountPoint` in not a mount point) returns `false`  
- `dev.df(): FileSystem[]`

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
    - 0: eagar mount. 

### Example of "lazy" mount
~~~
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
const dev=pNode.getDeviceManager();
await dev.mount({
   mountPoint:"/idb", fsType:"idb", options:{dbName: "my-idb",lazy:2}},
});

~~~