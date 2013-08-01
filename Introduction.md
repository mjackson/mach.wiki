mach is a fast, [promise](http://promises-aplus.github.io/promises-spec/)-based HTTP server for [node.js](http://nodejs.org). It includes a rich set of utilities for creating powerful, full-featured HTTP applications that are easy to reason about while operating in a fully asynchronous and non-blocking environment.

The basic unit in mach is an **application** (or app for short), which is simply a function with the following requirements:

  - It takes one argument, a **[request](Request Handling)**
  - It returns a **[response](Introduction#responses)**, or a promise for a response

The traditional "hello world" application in mach looks like this:

```js
function (request) {
  return "Hello world";
}
```

This app takes one argument, the request, and returns the string `"Hello world"` as the response. You can serve this app using `mach.serve`, which takes an app as its first argument and any server options as the second. In this case, we use the number `3000` to designate the TCP port we want to bind to.

```js
function app(request) {
  return "Hello world";
}

require('mach').serve(app, 3000);
```

### Requests

The `request` object that you get when an app is called is an instance of `mach.Request`. It contains numerous properties and functions that are useful for obtaining information about the request that you can read about [here](Request Handling).

### Responses

An [HTTP message](http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4) (request or response) consists of essentially three distinct parts:

  - A [status code](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)
  - The [headers](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html)
  - The [content (or body)](http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.3)

The response value from a mach app may be any one of these values, or some combination of them. For example, all of the following responses are perfectly valid:

```js
function app(request) {
  // Return a number to specify the status code.
  return 200;

  // Return a string, Buffer, or Readable stream to specify the response content.
  return 'Hello world';
  return new Buffer('Hello world');
  return require('fs').createReadStream('hello.txt');

  // Return an object with any of status, headers, and content properties.
  return {
    status: 200,
    headers: {
      'Content-Type': 'text/plain',
      'Content-Length': 11
    },
    content: 'Hello world'
  };
}
```

In addition to the synchronous style shown above, mach supports fully asynchronous generation of responses through the use of [promises](http://promises-aplus.github.io/promises-spec/). This means that if you need to do some I/O before you can generate the response (e.g. a database call) you can simply return a promise for a response value instead of the actual value. This could look something like this:

```js
function app(request) {
  return query('SELECT * FROM users WHERE username=?', 'mjackson').then(function (user) {
    // Return a welcome message as the response.
    return 'Hello ' + user.name + '!';
  });
}
```

In the more general case this pattern looks like this:

```js
function app(request) {
  return getSomeDataAsync().then(function (result) {
    return {
      status: 200,
      headers: { 'Content-Type': 'text/plain' },
      content: result
    };
  });
}
```

Check out [this video](http://www.youtube.com/watch?v=hf1T_AONQJU) if you need a refresher on promises.

### Error Handling

One of the really beautiful things about relying on promises for asynchronous operations is that we get error propagation all the way up the stack. This pattern gives mach the ability to gracefully handle errors that occur at arbitrarily deep places in the asynchronous call sequence. In the following example, if either `getUser` or `getTweetsFor` are rejected or `renderTimeline` throws the error will be handled gracefully by mach.

```js
function app(request) {
  return getUser('mjackson').then(function (user) {
    return getTweetsFor(user).then(function (tweets) {
      return renderTimeline(tweets);
    });
  });
}
```

In cases where mach does need to "catch" errors it simply issues a `500 Internal Server Error` response and logs the error to the request's error stream. Obviously this shouldn't be the acceptable normal operation for your server, but it does demonstrate mach's ability to gracefully recover when errors are thrown from arbitrarily deeply nested asynchronous operations.

Now that you know the basics of building applications in mach, check out the section on [middleware](Middleware) to learn how applications can be composed together to perform more complex tasks.