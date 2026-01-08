# Device manager 

Device manager mainly used to mount filesystems.

## Methods
Device manager can be get using `getDeviceManager`
~~~
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
const dev=pNode.getDeviceManager()
~~~
- `dev.mount(fstab:Fstab):Promise<void>`
   - mounts Filesystem. the parameter `fstab` may contain: 
      - `fsType` File system type, see below.
      - `mountPoint` mountPoint path in string
- `dev.unmount(mountPoint:string):Promise<boolean>`
   - Unmounts Filesystem from `mountPoint`
   - Returns `true` if unmount successfully, otherwise (The specified `mountPoint` in not a mount point) returns `false`  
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

# Options for IndexedDB

- `lazy` lazy level, only available in IndexedDB, see below.  

