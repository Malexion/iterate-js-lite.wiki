## __.count(obj, [func])

* `obj` Item to iterate over.
* `[func]` [Optional] function for handling the count, must return a value, if it is null, undefined or NaN it is not counted.

## Examples
```javascript
console.log(__.count([ 5, 21, 4, 30900 ]));
```