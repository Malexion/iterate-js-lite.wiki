## __.prop(obj, path)

* `obj` Item to search for the specified path.
* `path` String path can be like: 'myproperty' or 'chain.sub.myproperty.value' or even '' to return original object.

## Examples
```javascript
var prop = __.prop({ chain: { p: 2, v: 'hello' } }, 'chain.v');

console.log(prop);

prop = __.prop({ chain: { p: 2, v: 'hello' } }, 'chain.x.y.z.hello.world');

console.log(prop);
```