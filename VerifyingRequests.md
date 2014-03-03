Sometimes applications call web services to make something happen.  In those cases we're concerned with the data our application is sending; we want to make sure it conforms to the service interface.

```ruby
include PinchHitter

start_service host, port
connect host, port
# app does stuff here
received_messages '/make_reservation'
```

`received_messages` here will return a String array containing the body of every request made while pinch_hitter was standing in for the external service.  Obviously this could get pretty large, so make sure to use the `reset` method liberally.

If you want to verify HTTP headers, you can use the `received_requests` variant instead:

```ruby
# app does stuff here
last_request = received_requests('/glossary').last
last_request.body => ''
last_request.headers => '{
"GATEWAY_INTERFACE"=>"CGI/1.1", 
"PATH_INFO"=>"/glossary", 
"QUERY_STRING"=>"term=SGML", 
"REMOTE_ADDR"=>"127.0.0.1", 
"REMOTE_HOST"=>"localhost", 
"REQUEST_METHOD"=>"GET", 
"REQUEST_URI"=>"http://127.0.0.1:9292/glossary?term=SGML", 
"SCRIPT_NAME"=>"", 
"SERVER_NAME"=>"127.0.0.1", 
"SERVER_PORT"=>"9292", 
"SERVER_PROTOCOL"=>"HTTP/1.1", 
"SERVER_SOFTWARE"=>"WEBrick/1.3.1 (Ruby/2.0.0/2013-11-22)", 
"HTTP_ACCEPT_ENCODING"=>"gzip;q=1.0,deflate;q=0.6,identity;q=0.3", 
"HTTP_ACCEPT"=>"*/*", 
"HTTP_USER_AGENT"=>"Ruby", 
"HTTP_CONNECTION"=>"close", 
"HTTP_HOST"=>"127.0.0.1:9292", 
"HTTP_VERSION"=>"HTTP/1.1", 
"REQUEST_PATH"=>"/glossary"}'
```