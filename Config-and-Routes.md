Here I will some tips of how this API should work. As well as its routes.

The main route just displays a sample code

`{
  "title": "Node API do Rodrigo",
  "version": "0.0.1"
}`

I have developed a POST to customers on this path `/customers/` where you can create a new customer by sending a json like this one: 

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

------------------------------------------------------------------------------------------------------------

To see every product we have in our database send a GET to this path `/products/`. It will return something like this:

`[
    {
        "_id": "5be748ee5bd4e431f8f52e1b",
        "title": "Novasdfasfo pFFFFFroduto",
        "slug": "teaste6",
        "price": 19.9
    },
    {
        "_id": "5be748f75bd4e431f8f52e1c",
        "title": "Novasdfasfo pFFFFFroduto",
        "slug": "xxxxxxx",
        "price": 19.9
    }
]`
 
To create products send a post to this url `/products/` -- add token to the header of the request. Here's a sample of what the API is expecting:

`{
"title": "titleTest",
"slug": "slugTest",
"description": "descriptionTest" ,
"price": 19.90 ,
"active": "true" ,
"tags": [ "tag1", "tag1" , "tag1" ]
}`

You'll receive a message of success or failure.

To edit a product send a PUT to `/products/{productURL}` see the example: `/products/5be748ee5bd4e431f8f52e1b` with a json similar to the above one.

To delete a product sent a DELETE to `/products/{productURL}`.

You can also GET products by slug or tags by sending a GET request to the following urls `/products/slug/{slug}` and `/products/tags/{tag}`

------------------------------------------------------------------------------------------------------------

To create an order you should send a POST request to `/orders/` WITH the token in the header of the request. Here's a sample of what you should send:
`{
"customer":"5be894d5baa6571798657b5e",
"items": [{
        "quantity":2 ,
        "price":19.90,
        "product": "5be748ee5bd4e431f8f52e1b"
    },
    {
        "quantity":"1" ,
        "price":19.90,
        "product": "5be74a841c2c8909048ffc65"
    }
    ]
}`


`{`
`"customer":"5be894d5baa6571798657b5e",`
`"items": [{`
        `"quantity":2 ,`
        `"price":19.90,`
        `"product": "5be748ee5bd4e431f8f52e1b"`
    `},`
    `{`
        `"quantity":"1" ,`
        `"price":19.90,`
        `"product": "5be74a841c2c8909048ffc65"`
    `}`
    `]`
`}`
