Each time `seq` is invoked on a chain all callback functions related to `map`, `filter` and `reduce` steps are serialized and sent to the Web Workers.

While each Web Worker has a cache to avoid using different instances of the same function, if you are going to use the same function multiple times in your program it might make sense to send them to the Web Workers once and then simply make use of them.

You can do this by using the global context object.

The first thing you need to do is call `pjs.updateContext` by providing a function as a property of the `ctx` parameter:
```javascript
var promise = pjs.updateContext({
  add: function (x) { return x + 2; },
});
```

Once the global context has been updated you can use the global context key (`'add'`) instead of  sending a function as an argument for each step:
```javascript
var promise = pjs.updateContext({
  add: function (x) { return x + 2; },
}).then(function(){
  pjs(new Uint8Array([1,2,3,4])).map('add').seq()
    .then(function(result){
      // result is [ 3, 4, 5, 6 ]
    });
});
```