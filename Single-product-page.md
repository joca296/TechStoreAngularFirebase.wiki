The product page is split into two parts, product information and its reviews. If the product ID in the URL is invalid (the product doesn't exist) an alert will be displayed, notifying the user of the error.

## Product information

In this section, all information of the product is displayed. On the left hand side a bootstrap carousel slider is generated, showing product images. On the right hand side the product description, price and stock is displayed. Logged in users also see a form where they can add the product to their shopping cart.

## Adding products to shopping cart

Once the form for adding a product to the shopping cart is submitted, the number of units field is validated. The number must be at least one and there must be enough units in stock. If the given number is correct, the product is added to the user's shopping cart and the product quantity is reduced. Else, an error is displayed.

## Reviews

Product reviews are loaded from the review subcollection of the product. The review contains the user's uid, comment and the date when the review has been submitted. If there are no reviews for a specific product, an alert will be displayed. If the user is logged in, he/she can leave a comment by clicking the "Add review" button. A modal will be shown with a field to write the comment. Once submitted, the comment goes to validation. If the comment field is left empty or if the logged in user has already left a comment on that product, the comment won't be added to the review subcollection and the user is notified. An alert will be displayed if the user has successfully submited a review.

## Known issue

While the product is loading the invalid product ID alert will be shown, but it's removed once the product information has been loaded from the database.