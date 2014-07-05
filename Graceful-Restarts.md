When you start a server using `mach.serve`, it can be stopped by sending the process either an `INT` or `TERM` signal. However, sometimes you may want to give the server some time to finish handling in-flight requests before it shuts down. This is commonly referred to as a "graceful" restart.

To do this in mach, use the `timeout` option in `mach.serve` to specify the amount of time a server has (after calling `server.close`) to close normally before the process forcefully exits.

```js
require('mach').serve(function (request) {
  // ...
}, {
  timeout: 5000 // Five seconds.
});
```