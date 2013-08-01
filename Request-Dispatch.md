mach provides a flexible set of [middleware](Middleware) that make it easy to do path, location, and/or host-based dispatch of incoming requests.

At a high level, you can use a `mach.stack` to do all different kinds of routing in a single app fronted by middleware. The following example shows just a few of the possibilities:

```js
var app = mach.stack();

// Serve all requests to the "files" subdomain from /www/downloads.
app.map('files.example.com', function (app) {
  app.use(mach.file, '/www/downloads');
});

// Parse all request parameters into request.params. This will not
// run on requests to the "files" subdomain because the call to "use"
// is placed *after* the call to "map".
app.use(mach.requestParams);

// This route handles requests for "GET /".
app.get('/', function (request) {
  return theHomepageHtml;
});

// This route handles requests for "GET /posts".
app.get('/posts', function (request) {
  return getThePosts().then(sendJson);
});

// This route handles requests to "POST /posts/234/comments".
app.post('/posts/:post_id/comments', function (request) {
  var postId = request.route.post_id;
  var authorId = request.params.author_id;
  var commentBody = request.params.body;
  // ...
});

mach.serve(app);
```

Under the hood a `mach.stack` actually uses several other middleware to do the various kinds of routing it is capable of. The following sections describe these middleware in detail.

### Routing (Path-based dispatch)

A route may be used to specify an app that should handle a request based on the path that was used in the URL. It may be also be restricted to certain request methods, but this is not required.

When the router runs, it sets a `route` property on the request that contains the result of the match from the route on the URL. This value has getters and setters for any named parameters that were used in the original pattern (e.g. the `:post_id` part of `/posts/:post_id/comments`). It also has capture groups from the underlying RegExp that was used to match the URL.

```js
app.route('/', function (request) {
  // Handle any request to / including GET, POST, etc.
});

app.get('/posts/:post_id', function (request) {
  var postId = request.route.post_id;
  // Handle requests to GET /posts/:post_id
});
```

Routes may contain a splat (or wildcard) parameter, accessible via `route.splat`:

```js
app.post('/posts/*/comments', function (request) {
  var postId = request.route.splat;
  // ...
});
```

Routes may contain optional parameters:

```js
app.get('/posts/:post_id/comments.?:format?', function (request) {
  var format = request.route.format || 'json';
  // ...
});
```

Routes may also be specified using a regular expression:

```js
app.get(/\/posts\/(\d+)\/comments/, function (request) {
  var postId = request.route[1];
  // ...
});
```

### Mapping (Location and/or host-based dispatch)

You can use `map` to create nested stacks that dispatch requests according to strings that appear at the beginning of a URL. This is useful for "mounting" apps at certain URL prefixes, much the same way as you would mount a disk in a file system.

```js
var verifyAdmin = require('./verify-admin'); // A middleware we use to auth admins.
var adminApp = require('./admin-app'); // An app that shows an admin interface.

app.map('/admin', function (app) {
  app.use(verifyAdmin);
  app.run(adminApp);
});

app.get('/', function (request) {
  // ...
});
```

Mapping can also be used to host more than one domain at the same IP address. For example, you may want to host both `www.example.com` and `api.example.com` on the same server. If you've ever used the Apache web server, you may have used the [vhosts](http://httpd.apache.org/docs/2.2/vhosts/) module to do this.

In mach, you use the `map` method to do the same thing. In the example below, the app routes requests to `www.example.com` to the `www` app and requests to `api.example.com` to the `api` app.

```js
var www = require('./www'); // An app that serves requests for the www subdomain.
var api = require('./api'); // An app that serves API requests.

app.map('http://www.example.com', www);
app.map('http://api.example.com', api);
```