It has been 2 weeks since the coding phase has started and our focus is mainly on the upgradation of Server APIs. The first challenge was to implement the authentication mechanism in order to make the API more secure. After doing some research and some discussion with my mentor, Lionel, we will be finally implementing token-based authentication. More details can be found on the [blog](http://thejackalofjavascript.com/architecting-a-restful-node-js-app/)).

There was a major upgrade in the way unit test cases were defined. Earlier, we used to call the routes internally using the fake response to validate the backend logic. But now we are following a much flexible method to test API using Mocha and Chai. Chai is an assertion library for node and it helps us write test cases in beautiful and more realistic manner. Following are some code snippets just to point out the difference it has made.

 

write about mocha/chai 

write about pagination



write about next steps