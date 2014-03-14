mach includes a rich set of tools for handling HTTP requests. The core of this functionality is encapsulated in the `mach.Request` class. You get an instance of this class as the first argument to your app.

A `mach.Request` has many useful properties for obtaining information about the request. Where appropriate all properties and functions are **reverse proxy-aware**. This means that if your node server is sitting behind an Apache/nginx reverse HTTP proxy it will return the original values that were used in the request instead of those that were provided by the proxy.

Some of the most useful properties are:

  - `protocol` The protocol that was used in the request.
  - `host` The hostname that was used in the request.
  - `port` The port that was used in the request.
  - `path` The path of the request, without the hostname or query string. For example, if the request was `GET /path/to/resource?q=a%20query` then `request.path` will be `/path/to/resource`.
  - `url` The full canonical URL of the request. This is a reconstruction of the original URL used in the request (e.g. `http://www.example.com/path/to/resource?q=a%20query`).
  - `queryString` The query string used in the request.
  - `query` A parsed version of `request.queryString`.
  - `cookies` An object of cookie data that was sent by the client.
  - `isSsl` True if the request was made using SSL.
  - `isXhr` True if the request was made using XMLHttpRequest.

### Parsing Request Content

`mach.Request` includes support for handling all of the most common types content encodings on the web including:

  - `application/x-www-form-urlencoded` (regular HTML forms)
  - `multipart/form-data` (HTML forms that use `enctype="multipart/form-data"` for doing file uploads)
  - `application/json` (API clients that send JSON)

If you'd like to parse request content for every request you can use the `mach.params` [middleware](Middleware). This middleware automatically parses the query string and content of the request and stores the result in `request.params`.

```js
app.use(mach.params, {
  maxLength: Math.pow(2, 20)
});

app.run(function (request) {
  return JSON.stringify(request.params);
});
```

In this example the request parameters are simply converted to JSON and sent back in the response. The `maxLength` option is used to specify the maximum allowed size of the request content. If this length is exceeded a `413 Request Entity Too Large` is automatically returned to the client. This prevents clients from sending massive requests that could possibly hang your server.

Note: The default maximum request content length is 1M. You can change this by setting the value of `mach.Request.maxContentLength`. Also, note that when using `mach.params` the value of `request.params`  is **the union of query string and content data**. That means that if there is a query string parameter that has the same name as a content parameter its value in `request.params` will be the value of the content parameter.

### File Uploads

When a `multipart/form-data` request is received the `request.params` object will contain an object of data for every file that was uploaded. This object contains the following information about the uploaded file:

  - `path` The path to the temporary file on disk. This will be somewhere in `os.tmpDir()`. By default mach uses the prefix `MachUpload-` for all temporary files. Use the `uploadPrefix` option to `mach.params` to configure this.
  - `name` The original name of the uploaded file.
  - `type` The Content-Type of the file.
  - `size` The size of the file in bytes.

For example, the following HTML form:

```html
<form method="POST" enctype="multipart/form-data">
  <input type="file" name="the-file">
  <input type="submit">
</form>
```

would produce something like this when submitted:

```js
var app = mach.stack();
app.use(mach.params);

app.run(function (request) {
  console.log(request.params);
  // {
  //   "the-file": {
  //     "path": "/var/folders/60/988163fs1ybf/T/MachUpload-113418-16263-1ba8kq7",
  //     "name": "my-file.txt",
  //     "type": "text/plain",
  //     "size": 645
  //   }
  // }
});

mach.serve(app);
```

### Advanced Multipart Handling

If you don't want to use `mach.params` to automatically parse request content you can use `request.parseContent(maxLength, uploadPrefix)` to parse it as needed. If you never call this function the request content will simply be discarded and mach will not make any attempt to parse or even buffer it.

Note that when using this method for parsing request content you'll need to handle cases where the maximum content length is exceeded yourself. In order to do this, you need to catch instances of `mach.errors.MaxLengthExceededError`.

```js
function app(request) {
  return request.parseContent(maxLength).then(function (params) {
    // ...
  }, function (error) {
    if (error instanceof mach.errors.MaxLengthExceededError)
      return 413;
    
    throw error;
  });
}
```

### Streaming Uploads

By default mach stores all file uploads on disk in temporary files. You can override this behavior if you'd like and send the contents of a file upload directly to a network file storage like S3. To do so, you need to manually override the request's `handlePart` function. This function receives a `mach.multipart.Part` instance  as the request content is being parsed.

```js
var RSVP = require('rsvp');

function app(request) {
  // Override the request's multipart handling function to do custom
  // handling of the part, which is a mach.multipart.Part object.
  request.handlePart = function (part, uploadPrefix) {
    var deferred = RSVP.defer();
    var paramValue = { size: 0 };

    // Do whatever you want here.
    part.on('data', function (chunk) {
      paramValue.size += chunk.length;
    });

    part.on('end', function () {
      deferred.resolve(paramValue);
    });

    // The return value of this function is used as the value for this
    // parameter in the request's params hash. Like everything else in
    // mach, this value may be a promise that resolves to the final value.
    return deferred.promise;
  };

  // Call parseContent to actually begin parsing a request's multipart content.
  // The handlePart function will be called for every part found in the request.
  // Note: If the request is not encoded as multipart then handlePart isn't called.
  return request.parseContent().then(function (params) {
    return JSON.stringify(params);
  });
}
```