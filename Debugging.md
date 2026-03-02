## The import verification feature

The API contains provisional code for extra verification of uploaded _chunks_ of data, part of the existing file import functionality. The verification comes down to adding a few variables to the URL of every `PATCH` request sent to the API. These are:

* `offset`, a number that specifies number of bytes at which the chunk expressed with the body of the request, starts in the overall body of data (normally a _file_ on the client end)
* `chunk_size`, the size of the chunk, in bytes, _or_ the value `as-received`; if the latter, the API behaves as if the value matched number of bytes received as the body of the request, but will raise an error if the request does not use the so-called _chunked transfer encoding_; this parameter is a belt-and-suspenders assurance -- since the size of the chunk is otherwise implied in the size of the body of the request; if this variable is specified `offset` _must_ be specified as well
* `md5sum`, the MD5 signature of the chunk _or_ the value `return`; if specified, the API will digest the chunk on its own end; if the value is `return`, the API will include in the response the signature it computed, otherwise it will compare the values as part of verification; if this variable is specified, both `chunk_size` and `offset` _must_ be specified as well

### Example

Below is an example of the HTTP request status line for a so-called chunk request:

```http
PATCH /v1/p1337/files/stream/foo/bar?chunk=10&offset=5312&chunk_size=100000000&md5sum=be32eba61d80d4916d953526ba160240
```

## Setting per-request log level

The API allows switching (lowering or raising the threshold) of the logging _level_ that controls which messages emitted during processing, end up in the logs, as per Python's own [`logging`](https://docs.python.org/3.13/library/logging.html) conventions. The desired per-request level may be specified with the `Log-Level` header on any request to the file API, and messages emitted in context of processing the request will be part of the log, _regardless_ of the overall (configured) level.

> [!NOTE]
> The `Log-Level` header instructs the API to include messages of a given _level_ (and above, by nature of how `logging` works) in the logs, it doesn't cause the API to actually generate such messages where there were none earlier, it only will let them through the filter -- the API has to be actually emitting messages of the specified level or above.