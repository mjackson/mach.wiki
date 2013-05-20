mach provides a flexible set of [middleware](Middleware) that make it possible to path, location, and/or host-based dispatch of incoming requests.

### Path-based Routing

Most web servers include functionality for handling a request based on the path that was used in the HTTP request, and mach is no exception.

You can use the `mach.router` [middleware](Middleware) to designate apps that should run when the request URL matches a given regular expression or string pattern. When the router runs, it sets a `route` property on the request that contains the result of the match from the regular expression on the URL.

```js
var router = mach.router();

router.get('/say/*/to/*', function (request) {
  // matches /say/hello/to/world
  request.route; // { splat: [ 'hello', 'world' ] }
});

router.get('/users/:user_id', function (request) {
  var userId = request.route.user_id;
  // ...
});

mach.serve(router);
```

### Location-based Dispatch

TODO: Show how you can use a `mach.mapper` to do location-based request dispatch.

### Host-based Dispatch (i.e. Virtual Hosts)

At times you may need to host more than one domain at the same IP address. For example, you may want to host both `www.example.com` and `api.example.com` on the same server. If you've ever used the Apache web server, you may have used the [vhosts](http://httpd.apache.org/docs/2.2/vhosts/) module to do this.

In mach, you can use a `mach.mapper` [middleware](Middleware) to do the same thing.

```js
var mapper = mach.mapper();

var www = require('./www'); // The app that serves requests for the www subdomain.
var api = require('./api'); // The app that serves api requests.

mapper.map('http://www.example.com', www);
mapper.map('http://api.example.com', api);

mach.serve(mapper);
```

In the example above the `mapper` app will route requests to `www.example.com` to the `www` app and requests to `api.example.com` to the `api` app.
