When creating a product, all of the fields are required to have a value, category and subcategory ID must exist in the database and at least one image must be uploaded. 

The category dropdown menu is filled with the data from the category collection in the database. When changing the selection in the category dropdown menu, the subcategory dropdown menu is filled the same way as the categories. 

The user can upload multiple images to the site, it's done using an external dropzone npm package (link's in the Home section)

If all of the entered data is correct, the images are uploaded to the server and the data is saved in the database. Once completed, the user will be redirected to the home page.

