## Replace target string until conditions are met.

```javascript
// Ensure there are no space characters repeating.

var target = '  test    trim        item ';
var str = target.replaceWhile('  ', ' ', x => x.contains('  '));

console.log(str);
```