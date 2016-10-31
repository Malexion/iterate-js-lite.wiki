## __.group(obj, [func])

* `obj` Item to iterate over.
* `[func]` [Optional] Function/String to fetch the path to the item/property being evaluated into groups.

## Examples
```javascript
var groups = __.group([
   { name: 'Frank', income: 60000 },
   { name: 'Sally', income: 100000 },
   { name: 'Bob', income: 0 },
   { name: 'Jeff', income: 0 },
   { name: 'Mya', income: 100000 },
], x => x.income);

console.log(groups);
```