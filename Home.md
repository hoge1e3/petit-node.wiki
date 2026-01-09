[Home](https://github.com/hoge1e3/petit-node/)

Welcome to the petit-node wiki!

## petit-node API(In details)

- pNode.boot(options)
   - Initialize petit-node
   - `options` can include following attributes:
      - `aliases`
         - Specifies object that configures aliases.
         - The key is module path (that specifies after import)
         - The value is the module object which is imported
         - This allows use `import * as value from "key"` from programs in vitual file system.
      - `main` 
         - Specifies file(*.js) or directory(contains package.json) path of module which is automatically loaded
      - `fstab`
         - Specifies fils system table, See [devicemanager](dev) sections
      - `init` A function called on boot, the argument object has `FS` object in [@hoge1e3/sfile](https://www.npmjs.com/package/@hoge1e3/sfile). If the return value is file object, petit-node imports the file.
- pNode.importModule(path, base)
   - import ES module from vitrual file system
   - `path` is either npm package path or file path of the module
   - `base` is required if `path` is neither absolute file path nor path for [built-in module](builtins).
   - Return value is a promise of imported module object.
   - if the file content of module (or of depending modules) are changed, it is reloaded when import again
   - if there is ES modules that dependes on commonJS modules, they automatically "require"s.
- pNode.importModule(f)
   - like pNode.importModule(path, base) but `f` is a file object of [@hoge1e3/sfile](https://www.npmjs.com/package/@hoge1e3/sfile)
- `pNode.require(path, base)` / pNode.require(f) 
   - import CommonJS module in same manners in importModule.
- `pNode.getDeviceManager():DeviceManager`
   - gets [devicemanager](dev)
- `pNode.addAlias(path:string, value:any)`
   - Add built-in module. It allows import `value` from codes in virtual files using `import * as value from "path";`  
- pNode.addAliases(aliases)
   - Add built-in modules where alias is an object with `{ key:value }`.
- pNode.loadedModules():ModuleCache
   - get all loaded(imported or required) modules
   - The return value (ModuleCache) has following Map objects
      - `byPath`: The key is file path, the value is the [CompiledModule](CompiledModule).
      - `byURL`: The key is blobURL for generated code, the value is the [CompiledModule](CompiledModule).