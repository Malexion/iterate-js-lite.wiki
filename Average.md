## __.math.average(values, [func])

* `values` Array of the given values to process.
* `[func]` [Optional] Function to process the array with should return the values to process.

## Examples
```javascript
var result = __.math.average([ 1, 5, 22, 2, 3 ]);

console.log(result);

result = __.math.average([
   { value: 1 },
   { value: 5 },
   { value: 22 },
   { value: 2 },
   { value: 3 }
], x => x.value);

console.log(result);
```