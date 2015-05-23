All p-j-s operations are asynchronous. That means that when a call to `seq` is performed the result is not immediatly available (the return value of `seq` is not the operation's result). Instead you must either provide a callback or work with the return value of `seq` which is a `Promise`.

## Callbacks
If you decide to use a callback you simply need to provide a function to `seq` that matches the signature specified [here](https://github.com/pjsteam/pjs/wiki/API#chainprototypeseqerr-done). For example:
```js
var chain = pjs(new Uint32Array([1,2,3,4])).map(function(e){
  return e * 2;
});

chain.seq(function(err, result){
  if (err) { 
    // an error ocurred in the asynchronous computation
    throw new Error('panic'); 
  }
  
  // work with result, now it is [ 2, 4, 6, 8 ]
});
```

## Promises
The call to `seq` returns a [native browser promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). You can use the usual mechanisms to handle the success and error cases. For example, the following code mimics the behavior from the callbacks sample: 
```js
var chain = pjs(new Uint32Array([1,2,3,4])).map(function(e){
  return e * 2;
});

chain.seq()
  .then(function(result){
    // work with result, now it is [ 2, 4, 6, 8 ]
  })
  .catch(function(err){
    // an error ocurred in the asynchronous computation
    throw new Error('panic'); 
  });
```