Pinch Hitter wraps a simple Sinatra web service.  This web service has three "methods":  store, respond, and reset.  Messages are stored as simple strings for later responses.  Based on the store endpoint used (or url parameters), the web server knows to respond to the given endpoint with the given message.  Every stored message is enqueued to support multiple messages per endpoint.  After a matching request to that endpoint (GET, POST, PUT, DELETE, PATCH), a message is dequeued.

 * POST payload to /store/user will be returned when a GET, POST, PUT, DELETE, or PATCH to /user is called.
 * POST payload to /store?endpoint=user will prime the /user endpoint in the same way.

Pinch Hitter provides some helpers for doing simple loading and modifying of xml and json messages.  These messages live with the test code and are pushed over the wire to the web service  the same as any other POST to the /store endpoint.   In order to provide these helpers, it must know the directory where the messages are stored.

Lastly, Pinch Hitter provides hooks to start and stop the service from tests.