Here I will some tips of how this API should work. As well as its routes.

The main route just displays a sample code

`{
  "title": "Node API do Rodrigo",
  "version": "0.0.1"
}`

I have developed a POST to customers on this path `/customers/` where you can create a new customer by seding a json like this one: 

`{
  "name": "nameTest",
  "email": "emailTest@gmail.com",
  "password": "passwordTest"
}`

The password is secured through the md5 encryption.
This new user will then receive a wecolme email and a success message or a fail one.


To log in you will need to access this parh `/customers/authenticate/` send a json with email and encrypted password, just like the one below:

`{
  "email": "testEmail@gmail.com",
  "password": "acdfssd123fdaf@fasd-fer144-mj"
}`

If email and password match the ones in the database a token will be sent back. From now on, use this token on the headers of your requests when you want to access secured urls. See header example bellow:
![Example of header with token in x-access-token](https://i.imgur.com/6jJULZs.png)


