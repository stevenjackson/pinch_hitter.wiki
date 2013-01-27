Scenario:  Test A needs to mock a simple JSON response to verify that a portion of the application handles external data correctly.
````ruby
    include PinchHitter
  
    start_service host, port
    connect host, port
    store '/pricecheck', '{ "price": "$12.99"}'
````

When the application calls the url for host:port/pricecheck it will get the JSON back { "price": "$12.99"}