PS C:\Users\lukae\OneDrive\Desktop\mkkkkkk> node hello.js
node:internal/modules/cjs/loader:1607
  throw err;
  ^

Error: Cannot find module 'C:\Users\lukae\OneDrive\Desktop\mkkkkkk\hello.js'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1603:15)
    at wrapResolveFilename (node:internal/modules/cjs/loader:1145:27)
    at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1169:10)
    at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1196:12)
    at Module._load (node:internal/modules/cjs/loader:1370:5)
    at wrapModuleLoad (node:internal/modules/cjs/loader:261:19)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:173:5)
    at node:internal/main/run_main_module:33:47 {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}

Node.js v27.0.0-alpha.0.2.0
PS C:\Users\lukae\OneDrive\Desktop\mkkkkkk> 

PS C:\Users\lukae\OneDrive\Desktop\mkkkkkk> git --version
git version 2.56.1.windows.2
