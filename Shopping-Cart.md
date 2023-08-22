## Shopping Cart

### Creating a Shopping Cart

* As a logged in user, I want a Shopping Cart to always be available.
  * A Shopping Cart will be created when I sign up as a user.
  * The same Shopping Cart will persist throughout different sessions.
  * When I complete a purchase transaction, a new Shopping Cart will be created.


### View Shopping Cart

* As a logged in user, I want to be able to view all the products in my current Shopping Cart.


### Updating Shopping Cart

* As a logged in user, I want to be able to edit my Shopping Cart.
  * When I'm on the `/product/<int:id>` page: 
    * I can add the product to my Shopping Cart.
      * If the product is already in my cart, the quantity will update.
  * When I'm on the `user/<int:id>/cart` page:
    * I can update the quantity of a product.
    * I can remove a product.
  * I want to be able to complete the purchase transaction.


### Deleting Products

* As a logged in user, I want to be able to delete my Shopping Cart.
  * If I don't like the products in my Shopping Cart, I want a button that will create a new Shopping Cart.