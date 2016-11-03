## __.math.percentages(values, [func])

* `values` Array of the given values to process to return an array with given percentages of the total.
* `[func]` [Optional] Function to process the array with should return the values to process.

## Examples
```javascript
var result = __.math.percentages([ 1, 5, 22, 2, 3 ]);

console.log(result);

result = __.math.percentages([
   { value: 1 },
   { value: 5 },
   { value: 22 },
   { value: 2 },
   { value: 3 }
], x => x.value);

console.log(result);
```