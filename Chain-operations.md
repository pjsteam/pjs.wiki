Each call to `map`, `filter` or `reduce` returns a `Chain` instance. You can either call [`seq`](https://github.com/pjsteam/pjs/wiki/API#chainprototypeseqerr-done) on a chain to have all steps in the chain executed or you chain together other steps. For example:
```javascript
var xs = new Uint8Array([1,2,3,4]);

var chain = pjs(xs).map(function(e){
  return e * 3;
});

var evenChain = chain.filter(function(e){
  return e % 2 === 0;
});

evenChain.seq().then(function(evens){
  // evens is [6, 12]
});
```
> The benefit of chains with multiple steps is that the entire computation can be performed in the Web Workers without returning to the UI thread.

You can even create separate chains from a base chain, so some steps are repeated in all of them and some are specific:
```javascript
var xs = new Uint8Array([1,2,3,4]);

var chain = pjs(xs).map(function(e){
  return e * 3;
});

var evenChain = chain.filter(function(e){
  return e % 2 === 0;
});

var sumChain = chain.reduce(function(c, v){
  return c + v;
}, 0, 0);

evenChain.seq().then(function(evens){
  // evens is [6, 12]
  sumChain.seq().then(function(sum){
    // sum is [3,6,9,12]
  });
});
```