# Device manager 

Device manager mainly used to mount filesystems.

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
