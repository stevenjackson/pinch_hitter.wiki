For a test run, use Pinch Hitter in place of the normal external web service.  It will be necessary to configure the application under test to point to the Pinch Hitter service, generally something like localhost:9000.  It's usually easier if the endpoints (the part of the url after the host:port part) stay the same to make your tests more readable.  

During setup for the test, the test runner (cucumber, rspec, mintiest, whatever), can send messages to the Pinch Hitter service to be replayed when the application calls the corresponding endpoint.

[[horrible_diagram.png]]

So for a simple test

1.  Setup application
  * Configure to use Pinch Hitter as the external web service
2.  Test setup
  * Start Pinch Hitter
  * Connect to Pinch Hitter
  * Store an xml message at /findStuff
     `POST http://localhost:9000/store?endpoint=/findStuff <xml>`
3.  Execute test
  * Connect to application service
  * Run test that will cause a request to /findStuff 
     `on_page(StuffPage).search`
4.  Application requests external data
  * Pinch Hitter responds with message primed in step 2
     `xml = GET http://localhost:9000/findStuff `
5.  Test performs assertions.  Any failures are application issues rather than data provider glitches.
