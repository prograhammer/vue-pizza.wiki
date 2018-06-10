In this section of the tutorial we'll look at Authentication and OAuth2...

### Setup

The methods we need for Authentication in our app are the following:

- _install_ : This allows us to simply use `Vue.use(auth)` in our `main.js` entry to setup authentication.
- _setDefaults_ : Setup any defaults we need.
- _addInterceptors_ : We will need to intercept all auth http calls to do things like setting headers, refreshing tokens, and rejecting requests for invalid tokens.
- _isInvalidToken_ : A method for determining whether a response from the server is an invalid token response.
- _refreshToken_ : Handles making calls to the server to get a new token.
- _storeToken_ : Handles saving the new token to our Vuex store.
- _retry_ : A method for retrying the original request from the user (after checking that token is valid or refreshing if needed).

### Store Module

