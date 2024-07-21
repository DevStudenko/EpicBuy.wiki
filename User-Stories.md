# User Stories

## Create a User

  * Unregistered users can create new accounts by clicking the Sign Up button.
    * A username, email, and secure password are required for all user accounts.
    * Successfully creating a user account will redirect to the homepage.

## Log In

  * If there is no currently signed-in user account, the Log In page will be displayed.
    * To log in, users must enter either their username or email along with the password for their account.
    * Successfully signing in will redirect to the homepage.
                 
## Products
  * A signed-in user should be able to view product details.
  * A signed-in user should be able to add products to their cart.
  * An admin user should be able to create new products.
    * Successfully creating a product will add it to the product listings.
  * An admin user should be able to update existing products.
    * Successfully updating a product will reflect changes in the product listings.
  * An admin user should be able to delete products.
    * Successfully deleting a product will remove it from the product listings.
  * An admin user should be able to restock products.
  * Successfully restocking a product will update the quantity available.

## Reviews
  * A signed-in user should be able to review products they have purchased.
    * Successfully creating a review will display it on the product's page.
  * A signed-in user should be able to update their reviews.
    * Successfully updating a review will reflect changes on the product's page.
  * A signed-in user should be able to delete their reviews.
    * Successfully deleting a review will remove it from the product's page.

## Shopping Cart
  * A signed-in user should be able to view products in their shopping cart.
  * A signed-in user should be able to update individual cart item quantities.
    * Successfully updating an item quantity will reflect changes in the cart.
  * A signed-in user should be able to remove items from the cart.
    * Successfully removing an item will update the cart accordingly.

## Wishlist
  * A signed-in user should be able to view products on their wishlist inside their profile.
  * A signed-in user should be able to add products to their wishlist.
    * Successfully adding a product will display it in the wishlist.
  * A signed-in user should be able to remove products from their wishlist.
    * Successfully removing a product will update the wish list accordingly.

## Checkout
  * A signed-in user should be able to checkout and complete purchases using Stripe.
  * Successfully completing a purchase will process the payment and confirm the order.
