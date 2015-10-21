Here is a list of changes with v0.2.0:

Breaking changes
================

* Dropped support for node v0.8. It's time to move on.

* Connection object's `connect` event has been renamed to `ready` to more accurately describe the event.

* Result set stream objects are no longer simple EventEmitters that emit `row` events, but are now streams2+ object streams.

* Result set emitters no longer pass an `info` object to `end` event handlers. Instead, the result set info can be accessed via the `info` property on the result set emitter object itself (inside the `end` event handler). This same object also holds the `metadata` object when column metadata is requested (instead of as the second argument to result set stream `row` event handlers).

* `abort()` has been moved to the connection object. Additionally, the behavior has changed. In v0.1.x, `abort()` would simply drain a result set, essentially continuing the query but ignoring rows (in the case of a SELECT). In v0.2.x, `conn.abort()` actually spawns a new, temporary database connection and executes a `KILL` query (with an option to kill the original connection instead of just the currently running query).

* Removed `reusableAfterClose` configuration option. This option isn't really relevant anymore as connection objects are always reusable (but this may depend on your use of the `keepQueries` config option, if applicable).

* When the `keepQueries` config option is `false`, all outstanding queries will be notified appropriately when the connection closes early. For buffered queries, this means an Error object will be passed to the callback. For streamed queries, an `error` event will be emitted on the query object.

* `conn.query()` will now implicitly trigger a connection if `conn.connect()` was not already manually called.

* `info` properties (`affectedRows`, `numRows`, `insertId`) are now returned as strings instead of integers because internally they are represented by 64-bit unsigned integers. JavaScript cannot represent 64-bit integers (just doubles), so for consistency they are left as strings so as not to potentially lose precision.


Other new features/functionality
================================

* Added built-in support for buffering result sets. A lot of people were doing this already by wrapping the streaming interface, but having the libmariadbclient buffer results internally first is actually more performant (at least for large numbers of rows) since it means crossing the JS/C++ boundary less. Result set information (including any requested metadata) can be found on the `rows` argument passed to the callback under the `info` property.

* Added ability to forcefully kill the current client connection or just the current query with `conn.abort()`.

* When set to retrieve query metadata, column flags are now also available.
