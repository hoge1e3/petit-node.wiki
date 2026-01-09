# Representation of compiled modules
Compiled Modules can be get using `pNode.loadedModules()`

## ES Module
- `type`: `"ES"`
- `dependencies`: `CompiledModule[]` - Modules that this module depends on 
- `entry`
   - `file`: [File Object](SFile) - Javascript source file.
   - `sourceCode`: string - Source file content.
   - `timestamp`: number - Timestamp when this module is compiled. It may be different from timestamp(mtime) of the file if it is modified.
- `path`: `string` - Path of Javascript source file.
- `value`: `any` - The exported module value, return value of import statement for this module.
- `url`: `string` - BlobURL of Generated source code

## CommonJS Module
- `type`: `"CJS"`
- `dependencies`, `entry`, `path` are same as ES Module
- `value`: `any` - The exported module value, return value of require statement for this module.

## Built-in Module
