## References

- `key` in the authentication endpoints is the token associated with the user. To authenticate requests sent to the server, add the following header to the request in this exact format:
  ```json
  {"Authorization": "Token exampleKeyToken123456"}
  ```

- The API endpoints adhere to standard HTTP methods in their functions. `GET` is used to list model instances or retrieve a detailed model object. `POST` is used to create a new model instance. `PUT` and `PATCH` are used for updating existing objects, `PUT` for full updates, and `PATCH` for partial updates. A `PUT` endpoint could receive old data with partial updates and would treat them as a full update, all data fields have to be present though. Finally, `DELETE` is used to delete objects from the database.

- In the API, there are two main types of URLs, `example.com/api/model/` and `example.com/api/model/:id`. The first type can accept `GET` or `POST` requests. `GET` will list all items in the model, while `POST` will create a new object in the model. The second type can accept `GET`, `PUT`, `PATCH`, or `DELETE`. `GET` will retrieve the object with the id of `:id`, while `PUT` and `PATCH` will update that object, and `DELETE` will delete it. This applies to any url that has the `Model` keyword alongside the requests that are allowed. Any exception to this rule will be explicitly mentioned.

- The `Access` keyword defines user access to different urls. If a user attempted to access a route that doesn't allow it, The response will be `401 Unauthorized` or `403 Forbidden`.

- All api endpoints that have an associated `Model` are subject to pagination. This means that requesting data from the urls that list objects (i.e. `example.com/api/model/`) will give a response with the following format:
  ```json
  {
    "count":  "Number of pages",
    "next":  "A link to the next page",
    "previous":  "A link to the previous page",
    "results": [
      "The requested data"
    ]
  }
  ```
  The return values mentioned in the api documentations are all inside the `results` field.

- All timestamps are provided as ISO strings.

___

## API Documentation

**The base URL of all api endpoints is `[websiteDomain]/api/`**

<br>

### Authentication endpoints:

- auth/register/ (POST) `[Access: Anyone]`
  - first_name
  - last_name
  - email
  - password1
  - password2
  - phone_number (must be in this format "+201012345678")

  Returns a message that the verification email has been sent. Users have to verify their email before logging in.
<br>

- auth/login/ (POST) `[Access: Anyone]`
  - email
  - password
  
  Returns:
  ```json
  {"key": "user's token"}
  ```
<br>

- auth/logout/ (POST) `[Access: User]`
<br>

- auth/password/reset/ (POST) `[Access: Anyone]`
  - email

  Sends an email to the user with instructions to reset its password.
<br>

- auth/password/reset/confirm/ (POST) `[Access: Anyone]`
  - uid
  - token
  - new_password1
  - new_password2

  `uid` and `token` are obtained from the email. User have to log in afterwards.
<br>

- auth/password/change/ (POST) `[Access: User]`
  - new_password1
  - new_password2
  - old_password

  This would reset the user's password without logging out.
<br>

- /auth/profile/ (GET) `[Access: User]`

  Returns:
  ```json
  {
    "id": "user's id",
    "is_staff": "True or False",
    "email": "user's email",
    "full_name": "`first_name` + ' ' + `last_name`",
    "phone_number": "user's phone number",
    "added": "a timestamp of the profile creation",
    "last_modified": "a timestamp of the profile last edit"
  }
  ```
<br>

- /auth/all-profiles/ (GET) `[Model: Profile]` `[Access: Staff]`

  Returns all the registered profiles in the same format as `/auth/profile/`.
<br>

### Store endpoints:

- store/categories/ (GET) `[Access: Anyone]`

  Returns a list of categories.
<br>

- store/products/ (GET) `[Model: Product]` `[Access: Anyone]`

  Returns a list of all the products. See the details below.

  - Products can be searched using the following query parameters:
    - `q`: Can only be one parameter to search the name of the product. For example: `store/products/?q=Nokia`.
    - `category`: Can be many parameters to filter by categories. For example: `store/products/?category=Arduino&category=Sensor`.

    Both parameters can be used together.
<br>

- store/products/:id/ (GET) `[Model: Product]` `[Access: Anyone]`

  Returns:
  ```json
  {
    "id": "the product's id",
    "name": "the product's name",
    "description": "the product's description",
    "price": "the product's price",
    "image": "a url pointing to the image file",
    "categories": [
      "a list of the product's categories"
    ]
  }
  ```
<br>

- store/carts/ (GET, POST) `[Model: Cart]` `[Access: User]`
  - product_id
  - count

  `GET` returns a list of all the cart items, see the details below. `POST` creates a new cart item.
<br>

- store/carts/:id/ (GET, PATCH, DELETE) `[Model: Cart]` `[Access: User]`
  - count

  `GET` returns:
  ```json
  {
    "id": "the id of the cart item",
    "product": {
      "name": "the product's name",
      "description": "the product's description",
      "price": "the product's price",
      "image": "a url pointing to the product's image"
    },
    "count": "the count of the product on hold",
    "added": "a timestamp of the cart item creation",
    "compound_price": "the price of the product * the count"
  }
  ```
  `PATCH` updates the cart item. `DELETE` deletes the cart item.
<br>

- store/delete-carts/ (DELETE) `[Access: User]`

  Deletes all active carts of the user. This should be called before logging the user out.
<br>

- store/orders/ (GET) `[Model: Order]` `[Access: User]`

  Returns a list of all user orders, see below for details.
<br>

- store/orders/:id/ (GET) `[Model: Order]` `[Access: User]`

  Returns:
  ```json
  {
    "id": "the order's id",
    "carts": [
      "a list of all cart items with the same fields as `store/carts/:id/` except for `added` and `id`"
    ],
    "full_price": "the full price of the order",
    "placed": "a timestamp of the order creation",
    "delivery_time": "a timestamp of the time when the user can get the order"
  } 
  ```
  The order expires after 7 days of `delivery_time`.
<br>

- store/place-order/ (POST) `[Access: User]`

  Places the order for the user. This will assign all active cart items to an order. Returns an object with the same fields as `store/orders/:id/`.
<br>

- store/cancel-order/ (POST) `[Access: User]`
  - order_id

  Cancels the order with id `order_id`.
<br>

- store/history/ (GET) `[Model: History]` `[Access: User]`

  Returns a list of all user history, see below for details.
<br>

- store/history/:id/ (GET) `[Model: History]` `[Access: User]`

  Returns:
  ```json
  {
    "id": "the id of the history entry",
    "products": [
      "a list of all the products ordered, fields are:",
      {
        "name": "the product's name",
        "price": "the product's price",
        "count": "how many of the product was ordered",
        "compound_price": "`count` * `price`"
      }
    ],
    "full_price": "the full price for the order",
    "verified_on": "a timestamp of order verification"
  }
  ```
<br>

- store/verify-order/ (POST) `[Access: Staff]`
  - order_id

  Verifies that the order has been delivered and creates a history record.
<br>

- store/all-orders/ (GET) `[Model: Order]` `[Access: Staff]`

  Returns the orders of all users, see below for details.
<br>

- store/all-orders/:id/ (GET) `[Model: Order]` `[Access: Staff]`

  Returns:
  ```json
  {
    "id": "the order's id",
    "carts": [
      "a list of all carts with the same fields as `store/carts/:id/`, except for `id` and `added`"
    ],
    "customer": {
      "email": "the customer's email",
      "full_name": "the customer's full name",
      "phone_number": "the customer's phone number"
    },
    "full_price": "the full price of the order",
    "placed": "a timestamp of the order placement",
    "delivery_time": "a timestamp of the delivery time"
  }
  ```
<br>

- store/all-history/ (GET) `[Model: History]` `[Access: Staff]`

  Returns the history of all users, see below for details.
<br>

- store/all-history/:id/ (GET) `[Model: History]` `[Access: Staff]`

  Returns:
  ```json
  {
    "id": "id of the history entry",
    "customer": {
      "email": "the customer's email",
      "full_name": "the customer's full name",
      "phone_number": "the customer's phone number"
    },
    "verified_by": {
      "email": "the staff member's email",
      "full_name": "the staff member's full name",
      "phone_number": "the staff member's phone number"
    },
    "product": [
      "a list of all the products sold, fields are:",
      {
        "name": "the product's name",
        "price": "the product's price",
        "count": "the product count sold to the user",
        "compound_price": "`count` * `price`"
      }
    ],
    "full_price": "the full price of the order",
    "verified_on": "a timestamp of order verification"
  }
  ```
<br>