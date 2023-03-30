# HTML
* `GET` / - `StaticPagesController#FrontendIndex` 

## # API Endpoints
###  `session`
* `POST /api/session`
   - Creates a new session (login) with the provided email and password
* `DELETE /api/session`
   - Destroys the current session (logout)

### `users`
* `GET /api/users`
   - Returns a list of all users
* `POST /api/users`
   - Creates a new user with the provided username, email, and password
* `GET /api/users/:id`
   - Returns the user with the specified id
* `PATCH /api/users/:id`
   - Updates the user with the specified id with the provided username, email, and/or password
* `DELETE /api/users/:id`
   - Deletes the user with the specified id

### `businesses`
* `GET /api/businesses`
   - Returns a list of all businesses
* `POST /api/businesses`
   - Creates a new business with the provided name, city, state, zip_code, phone_number, price_range, and category
* `GET /api/businesses/:id`
    Returns the business with the specified id
* `PATCH /api/businesses/:id`
   - Updates the business with the specified id with the provided name, city, state, zip_code, phone_number, price_range, and/or category
* `DELETE /api/businesses/:id`
   - Deletes the business with the specified id

### `reviews`
* `GET /api/reviews`
   - Returns a list of all reviews
* `POST /api/reviews`
   - Creates a new review with the provided body, rating, business_id, and user_id
* `GET /api/reviews/:id`
   - Returns the review with the specified id
* `PATCH /api/reviews/:id`
   - Updates the review with the specified id with the provided body, rating, business_id, and/or user_id
* `DELETE /api/reviews/:id`
   - Deletes the review with the specified id