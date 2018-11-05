# Authentication

### createSession
  ````graphql
  mutation createSession($email: String!) {
    createSession(email: $email) {
      token
      securityCode
    }
  }
  ````
  
  ### verifyRegistration
  ````graphql
  mutation verifyRegistration($token: String!) {
    verifyRegistration(token: $token)
  }
  ````
  
  ### confirmRegistration
  ````graphql
  mutation confirmRegistration($token: String!) {
    confirmRegistration(token: $token)
  }
  ````
  
  ### me
  ````graphql
  {
    viewer {
      me {
        id
        displayName
        name
        email
      }
    }
  }
  ````
  
  ### signout
  
  ````graphql
  mutation signout {
    signout
  }
  ````