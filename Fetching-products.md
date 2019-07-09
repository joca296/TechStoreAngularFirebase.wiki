Once the landing page is loaded, all products are displayed and paginated using the external pagination npm package (link's in the Home section). Products are automatically updated on changes withoud a need for reloading the page.

## Searching products

On the left hand side of the page you can search products using the next criteria:
* Product name
* Category and subcategory
* Minimum price
* Maximum price
* Product stock (show only products in stock)

Any changes made in the search form is automatically submited and the products are filtered and paginated using the search criteria.

## Product cards

The product cards on the main section of the page contains it's product title, category, price, quantity and one of the images. For non-admin users, there is a link that leads to a page containing more information about the product. Administrators also have links for editing and deleting the product.

## Deleting products

It's done by clicking the "Delete" button on the product card on the home page. The option is only shown when logged in as an administrator. The product will be deleted from the products collection and it's images are also deleted.