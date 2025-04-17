I want to create a way to validate the state value ofer the complete lifecycle of an auth-flow.

# OpenId Connenct

## `state` Validation

### Phase 1

- To Do that the client must first request a state value from the server using an new endpoint
- The Server then generates a new state value that is random, and sufficiantly long and stores it in the cache. The key must have a life span of 20 minutes
- The server then sends the response back to the client.

### Phase 2 

- The client then uses the state value on initiating the authentication flow
- The Authentication Provider response with an auth_code and the state

### Phase 3

- The client sends the state, together with the auth_code to the exchange endpoint of the server
- the server checks whether the state is saved in Cache.
- if **not**: the state is invalid. A failed response is returned with statuscode 400 - **End**
- if **yes**: the state is valid

### Phase 4

- the state is removed from cache
- the main part of the code exchange starts


 



