## __.deepall(obj, func, [all])

* `obj` Item to deep iterate over.
* `func` Function to handle each iteration.
* `[all]` Toggles the HasOwnProperty check off if true.

## Examples
```javascript
__.deepall({
   value1: {
      key: 'pair',
      test: 234
   },
   foo: 'bar'
}, (value, key, event) => {
   console.log({ key: key, value: value });
});
```