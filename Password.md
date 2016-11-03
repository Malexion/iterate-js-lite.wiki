## __.gen.password([options])

* `[options]` [Optional] object containing extra params, `{ length: 16, alpha: '[...]', ints: '[...]', special: '[...]' }`

## Examples
```javascript
console.log(__.gen.password());
console.log(__.gen.password({ // will pull random characters in random order from the following (Default Options)
                    length: 16,
                    alpha: "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWYXZ",
                    ints: "0123456789",
                    special: "!@#$%^&*()+~|}{[]\:;?></="
                }));
```