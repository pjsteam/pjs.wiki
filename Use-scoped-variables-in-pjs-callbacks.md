Functions in JavaScript can capture variables as long as they are within the variable's lexical scope (thus becoming a closure). In JavaScript, `Function` objects cannot be passed as part of messages to Web Workers. This means that there is no out of the box mechanism to make variables that are available in the environment when the parallel computation is started accessible when executing the callback functions in each Web Worker.

To solve this problem, p-j-s introduces the `context` concept. There are two kinds of contexts
* Global context - Shared across all chains
* Local context - Specific to a particular step in a chain

The following code snippet shows how you can use each type of context:
```js
var xs = new Uint8Array([1,2,3,4]);

pjs.updateContext({
  max: 3
}).then(function(){
  pjs(xs).filter(function(e, ctx){
    return e <= ctx.max && e >= ctx.min;
  }, {
    min: 2
  }).seq().then(function(range){
    // range is [2,3]
  });
});
```

The [`pjs.updateContext`](https://github.com/pjsteam/pjs/wiki/API#pjsupdatecontextctx-done) call updates the global context and the [`WrappedTypedArray.prototype.filter`](https://github.com/pjsteam/pjs/wiki/API#wrappedtypedarrayprototypefilterpredicate-context) call provides the local context for the step.

When executing each step in a chain, the local context is merged with the global context (neither is modified) into a separate object, which is the `ctx` argument that the function in the previous code snippet accepts. If the same key is present in both the global and local context, the one in the local context is the one that will be avaible. Given the following code snippet, the available `ctx` for each function is displayed in _Figure 1_:
```js
var xs = new SharedUint8Array(4);
xs.set([1,2,3,4]);

pjs.updateContext({
  A: 0,
  B: 25,
  C: 44
}).then(function(){
  var chain = pjs(xs)
    .map(function(e, ctx){
      // code here
    }, { A: 5, B: 13 })
    .filter(function(e, ctx){
      // code here
    }, { A: 2, E: 9 })
});
```

![](https://github.com/pjsteam/pjs/blob/dev/docs/paper/context.png)
_Figure 1_