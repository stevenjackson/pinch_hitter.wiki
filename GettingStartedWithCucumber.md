It seems to work pretty well to create a class to extend with pinch_hitter behavior.  Like a [MockWebService](https://github.com/stevenjackson/pinch_hitter/blob/master/features/support/mock_web_service.rb).  I plop that in features/support.

```ruby
class MockWebService
  include PinchHitter

  def initialize(host, port)
    self.start_service host, port
    self.connect host, port
    self.messages_directory = File.join(File.dirname('.'), 'features', 'messages')
  end

end
```

Then from there it's just a matter of creating an instance of that class in [env.rb](https://github.com/stevenjackson/pinch_hitter/blob/master/features/support/env.rb#L18) or a hooks file.  It seems to work best to make the instance global, this is mostly due to the cost of creating a web service at runtime and the fact that ports don't close and become available to open as fast as we'd like in a test suite.

```ruby
def mock
  $mock ||= MockWebService.new app_host, app_port
end
```

**If you make this reference global, you probably want a background or hook to call `reset` before every test run.**

Since I put the `mock` method in features/support it's now available to me in my [steps](https://github.com/stevenjackson/pinch_hitter/blob/master/features/step_definitions/replay_steps.rb).  You could add it (or all of pinch_hitter) to Cucumber::World if you prefer.  I like the distinction provided by a named `mock` method, I rarely get confused which system I'm talking to.  For the acceptance tests that come with pinch_hitter, `mock` is pinch_hitter and `app` is a simple HTTP client.

```ruby
Given /^I setup my replay service$/ do
  mock.reset
end

Given /^I want a car rental$/ do
  mock.prime '/car_rental', :car_rental
end

When /^I make a reservation$/ do
  @response = app.post '/car_rental', '{"reservation": "yes"}'
end
```

## STOP THE LOG MESSAGES!

Yeah, I hear you.  Try this instead when starting pinch_hitter:
```ruby
class MockWebService
  include PinchHitter

  def initialize(host, port)
    self.silence_console
    self.start_service host, port
    ...
```
