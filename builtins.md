# Built-in modules

The following paths can be imported/required from user programs in virtual file system, or using pNode.importModule() from regular javascript.

 
## petit-node submodules
- `"pnode:main"`: petit-node itself.
- `"pnode:dev"`: [device manager](dev)

## Utility modules
[note] These modules are provided as long as petit-node itself depending these libraries, it may be removed on further version up
- `"pnode:jszip"`: JSZip,
- `"pnode:espree"`: espree,

## node.js compatible libraries or polyfills

The name of members for each modules are listed, but the each functionality may be unimplmented or different from original node.js

- `"fs"`
   - appendFile, appendFileSync, access, accessSync, close, closeSync, constants, cp, cpSync, exists, existsSync, link, linkSync, lstat, lstatSync, mkdir, mkdirSync, open, openSync, readdir, readdirSync, readFile, readFileSync, readlink, readlinkSync, realpath, realpathSync, rename, renameSync, rm, rmSync, rmdir, rmdirSync, stat, statSync, symlink, symlinkSync, unlink, unlinkSync, utimes, utimesSync, watch, watchFile, writeFile, writeFileSync, write, writeSync, promises, default
- `"os"`
   - platform, EOL
- `"path"`
   - resolve, normalize, isAbsolute, join, relative, toNamespacedPath, dirname, basename, extname, format, parse, sep, delimiter, win32, posix, _makeLong
- `"process"`
   - __fs, _cwd, env, argv, argv0, execPath, execArgv, pid, release, stdout, stderr, memoryUsage, exit, __setfs, cwd, chdir, nextTick, hrtime, versions, version, platform
- `"buffer"`
   - TYPED_ARRAY_SUPPORT, poolSize, from, alloc, allocUnsafe, allocUnsafeSlow, isBuffer, compare, isEncoding, concat, byteLength
- `"assert"`
   - default, fail, AssertionError, ok, equal, notEqual, deepEqual, notDeepEqual, deepStrictEqual, notDeepStrictEqual, strictEqual, notStrictEqual, throws, rejects, doesNotThrow, doesNotReject, ifError, match, doesNotMatch, strict
- `"util"`
   - format, deprecate, debuglog, inspect, types, isArray, isBoolean, isNull, isNullOrUndefined, isNumber, isString, isSymbol, isUndefined, isRegExp, isObject, isDate, isError, isFunction, isPrimitive, isBuffer, log, inherits, _extend, promisify, callbackify, default
- `"url"`
   - setPolyfill, pathToFileURL, parse, resolve, resolveObject, format, Url, default
- `"querystring"`
   - parse, decode, stringify, encode, default
- `"vm"`
   - createContext, runInContext, runInThisContext
- `"constants"`
   - default
- `"stream"`
   - Stream
- `"module"`
   - builtinModules, createRequire




Example: [Run in codepen](https://codepen.io/hoge1e3/pen/pvbbJpe?editors=1010)
~~~js
import * as pNode from "https://esm.sh/petit-node@1.6.9/dist/index.js";
await pNode.boot({
    fstab: [{mountPoint:"/tmp/",fsType:"ram"},],
});
const fs=await pNode.importModule("node:fs");
fs.writeFileSync("/tmp/index.mjs",`
// "fs" (or "node:fs") can be used.
import * as fs from "fs";
document.querySelector("#content").value=fs.readFileSync("/tmp/index.mjs","utf8");
`);
await pNode.importModule("/tmp/index.mjs");
~~~