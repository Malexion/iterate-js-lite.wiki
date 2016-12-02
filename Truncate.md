## Truncate up to a set number of characters.

Second param is an optional truncation indicator default being: `'...'`

```javascript

console.log('my long phrase'.truncate(7));
console.log('my long phrase my long phrase my long phrase'.truncate(15, ' :end: '));

```