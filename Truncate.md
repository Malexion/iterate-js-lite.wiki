## Truncate up to a set number of characters and choose the end of truncation indicator.

```javascript

console.log('my long phrase'.truncate(7));
console.log('my long phrase my long phrase my long phrase'.truncate(15, ' :end: '));

```