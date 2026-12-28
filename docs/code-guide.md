# Vue shop code guide

## Tracing a storefront request

Start in the [client](../client/) and record the request method and path. Match the path prefix in [server.js](../server/server.js) with the endpoint under [routes](../server/routes/). Check [middleware](../server/middleware/) if the request stops before the handler.

## Suggested check

Test a valid request and one with a missing required field. Check both the server response and the error shown in the storefront. Use local test credentials and keep secrets out of tracked files.
