#API Docs
All api endpoints are with respect to root. eg: `/api/users/` stands for `localhost:9000/api/users/`
##Users
###Login:
We use passport for authentication. Only local is implemented as of now, google and facebook also need to be done.  
`POST` to `/auth/local`:  
request:  
  `email:` Login Email Here  
  `password`: Password here  
response:  
  `token`: this is a token which will be valid for 5 hours, must increase this.
