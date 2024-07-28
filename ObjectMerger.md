`ObjectMerger` is a helper class with one main method called `merge` doing basically the same as [`Object.assign ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign), but in a recursive manner and with array concatenation:

```js
const {ObjectMerger} = require ('require-sliced')
const om = new ObjectMerger ()

const t1 = {
	name: 'users',
	label: 'System users',
	columns: {
		id: {TYPE: 'int'},
	},
	data: [
		{id: 1, label: 'admin'}
	],
	triggers: null,
}

const t2 = {
	name: 'users',
	label: undefined,
	columns: {
		id: {AUTO_INCREMENT: true},
		label: {TYPE: 'text'},
	},
	pk: 'id',
	data: [
		{id: 2, label: 'employee'}
	],
	triggers: {before_insert: 'RETURN;'},
}

om.merge (t1, t2) /* will be
{
	name: 'users',
	label: 'System users',
	pk: 'id',
	columns: {
		id:    {TYPE: 'int', AUTO_INCREMENT: true},
		label: {TYPE: 'text'},
	},
	data: [
		{id: 1, label: 'admin'},
		{id: 2, label: 'employee'}
	],
	triggers: {before_insert: 'RETURN;'},
})
*/
```
The main purpose of this class is to assemble pieces of application code stored in separate files subject to [`require`](https://nodejs.org/en/knowledge/getting-started/what-is-require/).
# Instance properties
The only property is named `sum`: this is the object mapping type names (see `getType` below) to corresponding type specific adding functions. Simply put:
```js
this.sum = {
  array: (a, b) => a.concat (b),
  object: (a, b) => this.merge (a, b),			
  scalar: (a, b) => a // but complains unless a != b
}
```
# Constructor
Takes no parameters, just fills in `this.sum`. Inheriting classes may add some options, extend the set of types etc.

# Methods
## getType (a)
For a given non-null `a`, returns:
* `'array'` if `Array.isArray (a)`
* `'object'` if `typeof a === 'object'` (no advanced checker like [`is-plain-obj`](https://github.com/sindresorhus/is-plain-obj#is-plain-obj) nor [`is-plain-object`](https://github.com/jonschlinkert/is-plain-object) is in use here)
* `'scalar'` otherwise (e. g. for function valued `a`)

## add (a, b, k)
Does the main job here: calls `getType` for `a` and `b` and if the results are the same, merges `b` into `a`; otherwise, throws an error.

When `a` or `b` is `null` or `undefined`, returns the other argument (which may be `null` or `undefined` too).

The `k` parameter is a name of the outer objects properties whose values are `a` and `b`. It doesn't affect the result, but may appear in error messages. Descendant classes may use this argument for some special needs.

## merge (a, b)
This top level method copies `b`'s content into `a` by calling `add` for each of `b`'s keys. Both `a` and `b` must be plain Objects.

# Events
## `complete`
This event is emitted after all `merge (a, b)` calls with the same `a` are executed and, so, some object is completely merged from its distinct parts. `ObjectMerger` doesn't emits this on its own, it's up to the caller (normally, a [ModuleMap](ModuleMap)) to decide which call was the last in sequence.

Handlers for this event are invoked with two arguments:
| Name | Type | Description
| ------------- | ------------- |-- |
| `value` | Object | The result of the last `merge`|
| `key` | String | The name to use for this object in the containing `ModuleMap` |