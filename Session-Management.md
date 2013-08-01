mach supports simple HTTP session management with several alternatives for storing session data. In order to use sessions in your app, use the `mach.session` [middleware](Middleware). When you do, the request object will have a `session` property that references a plain object of data stored in the session. Every subsequent request that uses that session shares the same data.

For example, the app below uses the `counter` session property to keep track of the number of requests that have been made in a session.

```js
var app = mach.stack();

app.use(mach.session, {
  // By default mach stores session data in cookies, but this can be changed
  // easily (see below). This secret value is used to ensure the client has
  // not tampered with the cookie before sending it back to the server.
  secret: 'my session secret'
});

app.run(function (request) {
  var session = request.session;

  if (!session.counter) session.counter = 0;
  session.counter += 1;

  return 200;
});

mach.serve(app);
```

On every request to this app the `counter` session variable is incremented by 1. Using this technique mach applications can persist data across multiple requests from the same client.

Note: The `session` object is serialized using `JSON.stringify` and deserialized using `JSON.parse`, so keep that in mind when storing properties in the session. Also, mach may use session properties whose names begin with an underscore (e.g. `_id` and `_expiry`), so you should avoid using them.

### Cookie Configuration

`mach.session` persists data between requests by storing a tiny bit of data in an HTTP [cookie](http://en.wikipedia.org/wiki/HTTP_cookie). The following options may be passed to `mach.session` to configure the cookie:

  - `name` The name of the cookie
  - `path` The cookie path
  - `domain` The cookie domain
  - `secure` Set true to only send the cookie over HTTPS
  - `httpOnly` Set false to enable access to the session cookie using JavaScript on the client

For example, the following app will only persist sessions over HTTPS:

```js
var app = mach.stack();

app.use(mach.session, {
  secure: true
});

app.run(function (request) {
  // ...
});

mach.serve(app);
```

### Session Storage

In addition to the cookie options listed above, you can use the `store` option to control how `mach.session` will actually store session data. The value of the `store` option should be an instance of a subclass of `mach.session.Store`. Currently, mach ships with the following session stores:

  - `mach.session.RedisStore` (stores data in [Redis](http://redis.io))
  - `mach.session.CookieStore` (stores data in HTTP [cookies](http://en.wikipedia.org/wiki/HTTP_cookie))
  - `mach.session.MemoryStore` (stores data in memory)

You specify a store to use with the `store` option.

```js
app.use(mach.session, {
  store: new mach.session.RedisStore({
    url: 'tcp://localhost:6379'
  })
});
```

The example above stores all sessions in a Redis instance at the given URL. If you don't specify a store `mach.session` uses a new instance of `mach.session.CookieStore` by default.

The session store is the object that is responsible for serializing/deserializing the session object. `mach.session` really just serves as a broker that coordinates between the request and the session store. When a new request is received, `mach.session` retrieves the value of the session cookie and passes it to the session store to retrieve the actual session object, which it stores in the `session` property of the request. On the way back upstream, it uses the session store to serialize the session into an opaque value that it puts back into the session cookie.

Each storage strategy has pros and cons and each may be useful in a certain scenario.

`mach.session.MemoryStore` is the fastest store because it stores session data in the memory of the same process as the server. The only piece of data that is stored in the session cookie is an id that is used to retrieve the session when a new request is received, so the cookie size is always very small which reduces latency. It's also the least useful because it isn't able to scale beyond a single process. It can, however, be useful in development and testing scenarios.

`mach.session.CookieStore` stores session data *in the actual session cookie* (see [the note below](Session-Management#securing-the-cookie-store) about securing this store). This allows this store to scale very well because cookies are sent from the client on every request so the server doesn't actually need to keep session data around. It also has pretty good performance because it only needs to deserialize data from the session cookie instead of retrieving it from a database. However, you are limited to storing 4k of data in a single cookie which could be a problem if you have a lot of session data. Also, sending cookies with every request [introduces some additional latency](http://yuiblog.com/blog/2007/03/01/performance-research-part-3/) which could also be a significant problem with large sessions.

`mach.session.RedisStore` uses [Redis](http://redis.io) to store session data. Like `mach.session.MemoryStore`, this store keeps request latency down by storing only a session id in the cookie. It then uses this id to retrieve the actual session data from Redis when a new request is received. Overall, this strategy makes good tradeoffs and is recommended for most production scenarios, especially if you're already using Redis elsewhere in your stack.

### Securing the Cookie Store

When using `mach.session.CookieStore` (the default) to store session data, it is very important to use a means of verifying that the client has not tampered with the cookie between requests. Otherwise your server is vulnerable to attacks that could be possible by a carefully crafted cookie.

For this reason **you must use a session secret** when using this store. Otherwise, there will be no way to verify that the client has not tampered with the session when the cookie comes back. To set the session secret, simply use the `secret` option to `mach.session` (as shown in the first example on this page) or pass that option directly to the store constructor.

```js
app.use(mach.session, {
  store: new mach.session.CookieStore({
    secret: 'a18ee67cba5dedd18188a093d537d38e0d443172da87e91eecc57ea0fdc60372'
  })
});
```

For best security, this value should be a cryptographically secure random value. You can use node's [crypto](http://nodejs.org/api/crypto.html) module to generate a random hex value easily.

```js
require('crypto').randomBytes(32).toString('hex');
```

The same value should be used whenever you restart your server, so you may want to keep it in an environment variable. When this value changes, all sessions that were created using the previous value are immediately invalid.