## API Endpoints

### `users`
* `POST api/users` - creates a user

### `session`
* `POST api/session` - logs in a user
* `DELETE api/session` - logs out a user

### `brands`
* `GET api/brands` - brands index page
* `POST api/brands` - create a new brand
* `GET api/brands/:id` - show a single brand
* `PATCH api/brands/:id` - edit a brand (checking whether only allowed to `current_user`)
* `DELETE api/brands/:id` - delete a brand (checking ^^ as well)

### `products`
* `GET api/products` - products index page
* `POST api/products/` - create a new product
* `GET api/products/:id` - show a single product
* `PATCH api/products/:id` - edit a product (checking whether only allowed to `current_user`)
* `DELETE api/products/:id` - delete a product (checking ^^ as well)

---------

## Frontend Routes
* `/`
* `/brands` - brands index
* `/products` - products index