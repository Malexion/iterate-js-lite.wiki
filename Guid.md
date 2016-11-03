## __.gen.guid([options])

* `[options]` [Optional] options block with params, `{ separator: '-', map: null }`

## Examples
```javascript
console.log(__.gen.guid()); // format: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

var store = {}; // Store them to prevent the unlikely event of duplication
console.log(__.gen.guid({ map: store }));
console.log(store);

console.log(__.gen.guid({ separator: '' })); // Change the separator
```