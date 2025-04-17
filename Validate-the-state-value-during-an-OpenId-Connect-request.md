I want to create a way to validate the state value ofer the complete lifecycle of an auth-flow.

- To Do that the client must first request a state value from the server using an new endpoint
- The Server then generates a new state value that is random, and sufficiantly long and stores it in the cache. The key must have a life span of 20 minutes
- The server then sends the response back to the client.
- The client then uses this value on initiating the authentication flow

