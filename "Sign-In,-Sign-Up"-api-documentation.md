1. `/api/auth/signIn` - **POST** request to use sign in function. With next request body

``{
    "userName": String,
    "password": String
}``

2. `/api/auth/signUp` - **POST** request to use sign up function. With next request body

``{
    "userName": String,
    "password": String
    "firstName": String,
    "secondName": String,
    "email": String,
    "phoneNumber": String,
 }``

3. `/api/auth/generate/password` - **GET** request to use generate password function. With no params
4. `/api/auth/generate/username` - **GET** request to use checking username and suggestion usernames. With next param `username:String`