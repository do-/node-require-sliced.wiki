`ModuleMap` is a class representing a collection of [modules](https://nodejs.org/api/modules.html):
* [loaded](ModuleLoader) from known filtered subtrees of the filesystem
* and then recursively [merged](ObjectMerger) by name.

It is a [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant with:
*  [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) keys corresponding to modules' [base](https://nodejs.org/api/path.html#pathbasenamepath-suffix) file names
* and [`Object`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) values representing preprocessed code modules.

Overall, this class represents a registry of application code.

# Constructor

The standard [constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/Map) is totally overridden, there is no way to set the initial content to ModuleMap.

```js
const {ModuleMap} = require ('require-sliced')

const myModuleMap = new ModuleMap ({
  dir: {
    root: ['/opt/myProject'], 
//    filter: (str, arr) => arr.at (-2) === 'Model', // **/Model/*
//    live: false,
  },
// ext: '.js',
// watch: false,
// merger: new myObjectMerger (someOptions)
})
```
The only parameter here is a bag of options where:
* `dir`, `ext`, and `watch` are passed to the [ModuleLoader](ModuleLoader) constructor, which result is stored as the `loader` property;
* `merger`, a new [ObjectMerger](ObjectMerger) by default, is stored as is.

# Methods
## get (key)
The standard [get](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get) method is rewritten so:
* the `key` must be a [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String);
* if `key` is not found or `loader.isModified (key)` returns `true`:
  * `loader.require (k)` is scanned through 
    * if none if found, it throws an Error;
  * each `value` obtained is stored by calling `set (key, value)` (with merging, see below);
* finally, 
  * the `complete` event is emitted by means of [`merger`](ObjectMerger);
  * `super.get (key)` is returned.

## load ()
This method scans through `loader.requireAll ()` result and for each `[name, module]` pair obtained:
* stores it by calling `set (name, module)` (with merging, see below);
* finally, emits the `complete` event by means of [`merger`](ObjectMerger) for each existing entry.

## set (key, value)
The standard [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is rewritten so for an existing `key`, the new `value` is [`merged`](ObjectMerger) into the old one instead of overwriting it.

In this class, `set` is called internally by `get` and `load` and not intended for direct use.