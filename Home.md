Originally, pinch_hitter was designed to help with test data management.  It could stand in for those external services that provide data to your application. See [[UsingPinchHitter]] for the basic idea behind this gem.  [[UnderTheCovers]] describes the details, while [[SimpleMessage]], [[ComplexMessage]], [[MultipleEndpoints]], and [[RegisterModule]] describe some usage scenarios.

Sometimes, you interface with external services and need to verify that your application is doing the right thing.  See [[VerifyingRequests]] for details.

[[GettingStartedWithCucumber]] describes how to quickly add pinch_hitter to your cucumber (or rspec, minitest, etc) environment and use it from your steps.