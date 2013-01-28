Sometimes it's easier to capture real messages from an external system and serve them up as desired in a test system.  This is useful if the test data is good, but the service is unreliable.

Scenario:  Pass a lengthy message previously captured to the filesystem.  The file is an xml file located at messages/tower_city_stores.xml

````ruby
    include PinchHitter
  
    start_service host, port
    connect host, port
    messages_directory = File.join(File.dirname('.'), 'messages')
    prime '/findStores', :tower_city_stores
````

Pinch Hitter will look for messages in the specified messages_directory.  It will determine the type of the message from the file extension.

***
Another alternative is to take a captured message and use it as a template.  Pinch Hitter provides simple substitutions for xml and json messages.

````ruby
   prime '/availableSeats', :jacobs_field_available_seats, "Date" => "05-01-2014"
````

For xml files the "Date" key matches a `<Date>` tag.  `<Date>04-09-2013</Date>` becomes `<Date>05-01-2014</Date>` in the response message.

Likewise, for json files, "Date" matches a Date key.  `Date: 04-09-2013` becomes `Date: 05-01-2014`

xml files can also have attributes replaced using this format:

````ruby
   prime '/availableSeats', :jacobs_field_available_seats, "Game@opponent" => "Houston Astros"
````

Would change `<Game opponent="Detroit Tigers">` to `<Game opponent="Houston Astros" />`

Notes:
 * Multiple overrides can be passed in the hash
 * The replacements are simple, only the first match found is replaced.