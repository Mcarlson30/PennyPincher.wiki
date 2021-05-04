# `api/auth`

`POST /login`
*  This route logs a user in.

`GET /logout`
*  This route logs a user out. 

`POST /signup`
*  This route allows a user to sign up for an account.

# `api/users`

`GET /`
*  This route returns a list of all registered users.

`GET /:id`
*  This route returns a single user.

# `api/transactions`

`GET /`
*  This route returns a list of all transactions.

`PUT /:id`
*  This route edits a transaction.

`DELETE /:id`
*  This route deletes a transaction.

# `/api/bills`

`POST /`
*  This route creates a new bill.

`PUT /:id`
*  This route edits a bill.

`DELETE /:id`
* This route deletes a new bill.

# `/api/budgets`

`POST /`
*  This route adds a new bill.

`PUT /:id`
*  This route edits a bill.

`DELETE /:id`
*  This route deletes a bill.