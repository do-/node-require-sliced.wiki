`require-sliced` is a node.js library implementing some tools for working with [modules](https://nodejs.org/api/modules.html) which source code is spread across multiple eponymous files located in different directories.

# Installation
```sh
npm i require-sliced
```

# Usage
```js
const {ModuleMap} = require ('require-sliced')

const codeRegistry = new ModuleMap ({
  dir: { // see https://www.npmjs.com/package/fs-iterators
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-1) === 'API', // **/API/*
//    live: false,
  },
// ext: '.js',
// watch: false,
// merger: new myObjectMerger (someOptions)
})

// codeRegistry.load () // all at once: makes sense when watch === false

codeRegistry.get ('users').selectUsers ()
```