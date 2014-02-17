Simple replay in FIFO order won't do the job?  You want more power?  Pinch Hitter will let you register your own modules to handle requests.

Scenario:  Response should vary based on request and request order is non-deterministic.

Create a module with a respond_to(message) method

````ruby
  module LeanDogHandler
    def respond_to(message)
      if message.include? 'Leandog'
        result = "Where's Otis?"
      elsif message.include? 'Cleveland'
        result = "Iggy is skateboarding"
      else
        result = "No dogs here!"
      end
      "<response>#{result}</response>"
    end 
  end
````

Then include it in your setup step for Pinch Hitter

````ruby
    include PinchHitter
  
    start_service host, port
    connect host, port
    register_module '/dogSitter', LeanDogHandler
````

Now any requests to the /dogSitter endpoint will be sent to the LeanDogHandler module
