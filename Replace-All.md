## Replace all instances in target string.

```javascript
var str = '{0}/path/{0}/{1}'.replaceAll('{0}', 'fish').replaceAll('{1}', 'stix');

console.log(str == 'fish/path/fish/stix');
```