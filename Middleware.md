The real power in building HTTP applications with mach comes through the use of middleware. You may already be familiar with the concept of using middleware to build web apps if you've ever used a framework like [Django](https://www.djangoproject.com) or [Ruby on Rails](http://rubyonrails.org).

### Middleware Primer

If you're not familiar with the concept of middleware in web apps, all you need to understand is that a middleware is simply a function that calls another function. It really is that simple.

Remember that in mach an app [is really just a function](Introduction) that looks like this:

```js
function app(request) {
  return "Hello world";
}
```

If we were to call our app from within another function (the middleware) it would look like this:

```js
function middleware(request) {
  return app(request);
}
```

Now, because of the way that mach [handles response values](Introduction#responses) we actually use `request.call(app)` instead of `app(request)`, but it basically does the same thing. Middleware can do any of the following:

  - Modify the request before passing it "downstream" to the app
  - Modify the response before returning it back "upstream"
  - Have some other side effect, such as creating a log entry

For example, a very basic logging middleware in mach might look like this:

```js
function logger(request) {
  var date = new Date;
  return request.call(app).then(function (response) {
    console.log('[%s] %s %s %s', date, request.method, request.path, response.status);
    return response;
  });
}
```

This middleware records the date when it first sees the request and then uses data from the request and the response to create a meaningful log entry after the response is received from the app. Then it passes the response upstream.

Note: It is very common when talking about middleware to use the terms **upstream** and **downstream** to describe the position of a piece of middleware relative to others in the stack. A piece of middleware that is said to be *upstream* from another is simply one that was called before it.

### Using Middleware

mach comes bundled with lots of different middleware to accomplish many common tasks when building HTTP servers including [session management](Session Management), content negotiation, [multipart handling](Request-Handling#advanced-multipart-handling), and much more. You use middleware in mach by putting it into a `mach.stack`.

```js
var stack = mach.stack();

stack.use(mach.gzip);           // Gzip-encode responses
stack.use(mach.commonLogger);   // Log responses
stack.use(mach.params);         // Parse request bodies
stack.use(mach.session);        // Provide HTTP sessions

stack.run(function (request) {
  // ...
});

mach.serve(stack);
```

Using a `mach.stack` makes it easy to see where middleware sit in the stack and in what order they are called. In the example above the request will go through each middleware in order from `mach.gzip` to `mach.session` before being passed to the app specified in the call to `stack.run`.

It's important to note that **both middleware and apps have the same function signature and return type**. This allows them to be composed together without regard for whether a function is technically a middleware or an app. For example, notice in the example above how the `mach.stack` instance is passed straight to `mach.serve`, which takes an app as its first argument. You're able to do this because **middleware are apps**. The sole reason for using two different terms to describe them in the first place is to have a way to describe an app that is responsible for calling another app (i.e. a middleware) versus one that does not.

### Writing Middleware

It should be apparent how to write middleware from the previous `logger` example already given on this page. However, you may have noticed that the `logger` middleware example somehow magically had a reference to the `app` it is supposed to call. But where did it come from?

In practice, middleware functions are defined with their downstream app already in scope. Thus, expanding on the `logger` example, we could write a function that would generate a `logger` by calling it with the downstream app as its first argument. A common pattern is to pass additional arguments to this function that serve as configuration options for the middleware.

```js
function makeLogger(app, outputStream) {
  outputStream = outputStream || process.stderr;
  return function logger(request) {
    // ...
  };
}
```

In this example the first argument to `makeLogger` is the downstream app and the second argument is a stream that the `logger` should write its log messages to.

When using a `mack.stack` to compose middleware, it builds the call stack by passing the downstream app to each middleware in the stack as the first argument, along with any other arguments that were provided to the call to `stack.use`. Thus, we could use the `makeLogger` function within a `mach.stack` like this:

```js
var stack = mach.stack();

stack.use(makeLogger, process.stdout);
stack.run(app);

mach.serve(stack);
```

In this example the `mach.stack` middleware will automatically call the `makeLogger` function with the `app` as the first argument and `process.stdout` as the second.