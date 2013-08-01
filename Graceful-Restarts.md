When you start a server using `mach.serve`, it can be stopped by sending the process either an `INT` or `TERM` signal. However, sometimes you may want to give the server some time to finish handling in-flight requests before it shuts down. This is commonly referred to as a "graceful" restart.

To do this in mach, set `mach.gracePeriod` to the amount of time a server has (after calling `server.close`) to close normally before the process forcefully exits.

```js
var mach = require('mach');

mach.gracePeriod = 5000; // Five seconds.

mach.serve(function (request) {
  // ...
});
``` 