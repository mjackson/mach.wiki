mach can serve a directory of static files and will set cache control headers like `Last-Modified`and `ETag`. If the request targets a directory, mach can be configured to try and serve one or several index files (e.g. `index.html`).

Use the file middleware like any other [middleware](https://github.com/mjackson/mach/wiki/Middleware) in mach:

```javascript
var path = require('path');
var stack = mach.stack();

stack.use(mach.file, {
  root: path.join(__dirname, 'public')
});

mach.serve(stack, 3000);
```

The following options are supported:

* **root** – The path to the root directory to serve files from
* **index** – An array of file names to try and serve when the request targets a directory (e.g. `["index.html", "index.htm"]`). May simply be truthy to use `["index.html"]`
* **useLastModified** – Set this true to include the `Last-Modified` header based on the mtime of the file. Defaults to `true`
* **useEtag** – Set this true to include the `ETag` header based on the MD5 checksum of the file. Defaults to `false`
