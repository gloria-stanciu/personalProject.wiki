## Authentication
* User signup: POST ➟ _`/api/auth/register`_
* User login: POST ➟ _`/api/auth/login`_
## Users
* Get all users: GET ➟ _`/api/users`_
* Get users by id: GET ➟ _`/api/users/:id`_
* Update user: PUT ➟ _`/api/users/:id`_
## InMoney
* Get all money added of a user: GET ➟ `_/api/inMoney/:userId_`
* Add money in a user account: POST ➟ `_/api/inMoney/:userId_`
* Update a money insertion: PUT ➟ `_/api/inMoney/:userId/:inMoneyId_`
* Delete a money insertion:  DELETE ➟ `_/api/inMoney/:inMoneyId_`