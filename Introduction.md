mach is a fast, [promise](http://promises-aplus.github.io/promises-spec/)-based HTTP server for [node.js](http://nodejs.org). It includes a rich set of utilities for creating HTTP applications that are easy to reason about, while still operating in a fully asynchronous and non-blocking environment.

The basic unit in mach is an *application* (or app for short), which is simply a function with the following requirements:

  - It takes one argument, a request
  - It returns a [response](Introduction#responses), or a promise for a response

The "hello world" application in mach looks like this:

```js
function (request) {
  return "Hello world";
}
```

When you think about it, servers themselves are like functions in a very fundamental way: given a set of inputs, they produce an output. Applications in mach are designed to reflect this simple and powerful principle.

You can serve the app above using `mach.serve`, which takes an app as its first argument and any server options as the second. In this case, we use the number `3000` to designate the TCP port we want to bind to.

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

mach supports fully asynchronous operation through the use of [promises](http://promises-aplus.github.io/promises-spec/). This means that if you need to do some I/O before you can generate the response (e.g. a database call) you can simply return a promise for a response value instead of the actual value. This could look something like this:

```js
function app(request) {
  return query('SELECT * FROM users WHERE username=?', 'mjackson').then(function (user) {
    return 'Hello ' + user.name + '!';
  });
}
```

One of the really beautiful things about relying on promises for asynchronous operations is that we get error propagation all the way up the stack. This pattern gives mach the ability to keep the server running no matter where you may throw in your promise chain. In the following example, if any one of the promises in the chain is rejected (i.e. "throws") the error will be handled gracefully by mach.

```js
function app(request) {
  return getUser('mjackson').then(function (user) {
    return getTweetsFor(user).then(function (tweets) {
      try {
        return renderTimeline(tweets);
      } catch (err) {
        throw new Error('Error rendering timeline: ' + err);
      }
    });
  });
}
```

In cases where mach does need to "catch" errors it simply issues a `500 Internal Server Error` response and logs the error to the request's error stream. Obviously this shouldn't be acceptable normal operation for your server. This is just to demonstrate that at least we're able to prevent the entire process from crashing when errors are thrown from arbitrarily deep nested asynchronous operations.

For more info about composing applications together to handle more complex tasks, check out the section on [middleware](Middleware).