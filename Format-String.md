## Format a string template.

Should be familiar to those from .net, it should be noted that string concatenation, array join and interpolation are still 25% faster than this method.

## Examples
```javascript
var template = '{0}/{1}/{0}';

console.log(template.format('foo', 'bar'));

console.log('{0}/{1}'.format('foo', 'bar'));
```