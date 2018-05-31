One of the great advantages of web components is that your application may use third party modules, thus reducing development time by reusing code that is proven to work. _weldkit_ uses _npm_ to manage module dependencies, so the first step in developing a module is to initialise it as follows:

```bash
mkdir MyModule
cd MyModule
npm init
```

Weldkit is also needed:

```bash
npm install weldkit
```

The structure of a _welkit_ module is the following:

```
.
├── dist
│   ├── view
│   │   └── main.html
│   └── service
│       └── CalculatorService.js
├── library
├── src
│   ├── html
│   │    └── main.html
│   ├── less
│   │    └── bootstrap
│   │        └── base.less
│   ├── sass
│   └── jsx
│       └── service
│           └── CalculatorService.jsx
├── node_modules
├── main.js
└── package.json
```
The dist folder stands for _distribution_ and holds the compiled sources. The src folder stands for _source_ and holds source code that needs to be compiled. Usually the files contained in the src folder are not used directly by the module. The library folder holds third party library files that are not handled by npm.