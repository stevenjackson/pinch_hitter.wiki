Pinch Hitter can stand in for more complicated workflows, web services, a multitude of services.

Each endpoint has its own FIFO queue.  Once a message is served, it's gone from the replay server.

***
App 1 makes a series of requests to complete it's workflow.  To test the complete workflow, the test could prime the replay service in a setup step:

````ruby
    include PinchHitter

    start_service host, port
    connect host, port
    messages_directory = File.join(File.dirname('.'), 'messages')

    prime '/findStores', :tower_city_stores
    prime '/findItem', :store_inventory
    prime '/findPrice', :item_prices
    prime '/purchase', :purchase_info
    prime '/track', :tracking_info
````
***
App 2 queries a SOAP service for results.  SOAP web services tend to have the same endpoint while specifying different "methods" in the payload of the xml message.  Since Pinch Hitter just returns everything FIFO, this isn't an issue.

````ruby
    include PinchHitter

    start_service host, port
    connect host, port
    messages_directory = File.join(File.dirname('.'), 'messages')

    prime '/storeService/call', :tower_city_stores
    prime '/storeService/call', :store_inventory
    prime '/storeService/call', :item_prices
    prime '/storeService/call', :purchase_info
    prime '/storeService/call', :tracking_info
````

***
App 3 queries multiple services to find results.  First messages are captured from each service.  Note these messages could be different types.

yahoo_stores.json
amazon_stores.xml
msft_stores.xml

Presuming the application under test has configurable URLs for the external web services, all three services could be treated as separate endpoints on the same Pinch Hitter instance.  
````ruby
    include PinchHitter

    start_service host, port
    connect host, port
    messages_directory = File.join(File.dirname('.'), 'messages')

    prime '/findStores', :yahoo_stores
    prime '/amzn/storerepo/gateway', :amazon_stores
    prime '/bing', :msft_stores
````

If for some reason all the services use the same endpoint, it would be necessary to run multiple instances of the Pitch Hitter service. 