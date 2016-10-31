## __.options(base, params)

* `base` Object to layer onto.
* `params` Item to check for fusion.

## Examples
```javascript
var mySampleFunction = function(params) {
   var options = __.options({ foo: 'bar', deep: false }, params);
   return options;
};

console.log(mySampleFunction({ foo: 2 }));
console.log(mySampleFunction({ foo: 'xyz', deep: true }));
console.log(mySampleFunction()); // checks for the existence of params so you still get the base set.
```