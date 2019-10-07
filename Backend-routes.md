## HTML
* GET / static_pages#root

## API Endpoints
### users
`only:[:create]`
* POST /api/users - signup
### session
`only:[:create, :destroy]`
* POST /api/session - login
* DELETE /api/session - logout
### shelved_books
`only: [:create, :destroy]`
* POST api/shelved_books - create new joins relationship
* DELETE api/shelved_books/:id - delete joins relationship
### shelves
`only: [:create, :destroy, :update]`
* POST api/shelves - create new shelf
* PATCH api/shelves/:id - update shelf data
* PUT api/shelves/:id - update shelf data
* DELETE api/shelves/:id - delete non-default shelf
### reviews
`only: [:create, :destroy, :update]`
* POST api/reviews - create new book review
* PATCH api/reviews/:id - update book review
* PUT api/reviews/:id - update book review
* DELETE api/reviews/:id - delete book review