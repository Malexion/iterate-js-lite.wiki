## __.filter(obj, func)

* `obj` Item to iterate over.
* `func` Function passed `(value, key, event)` should return true/false indicating whether or not to keep the key/value pair.

## Examples
```javascript
var filteredArray = __.filter([ 1, 2, 3, 4, 5, 6, 7 ], x => x > 3);

console.log(filteredArray);

var filteredObject = __.filter({ fish: 'stix', foo: 'bar', 5: 0 }, x => !__.is.number(x));

console.log(filteredObject);
```