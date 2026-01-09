# Representation of compiled modules
Compiled Modules can be get using `pNode.loadedModules()`

## ES Module
- type: "ES"
- `dependencies`: `CompiledModule[]` - Modules that this module depends on 
- `entry`
   - `file`: [File Object](SFile) - Javascript source file.
   - `sourceCode`: string - Source file content.
   - `timestamp`: number - Timestamp when this module is compiled. It may be different from timestamp(mtime) of the file if it is modified.
- `path`: `string` - Path of Javascript source file.

## CommonJS Module


## Built-in Module
