### USER PROBLEM, VALIDATION, INTERVIEW

**Ideation/Hypothesis (from Eli)**
<br> Create "bulk upload", so user can upload **a lot of product at once**
<br> To make the process of adding products faster, user can **upload all the products in 1 single file**.

**User Goal**
<br> User can upload multiple products at once.

**User Problem**
<br> It takes time for user to add a lot of products to the platform.

**Validate the Ideation/Hypothesis**
<br> Do the users need the bulk upload? What kind of users that need the feature?
<br>
<br> To validate the ideation, I decided to take short interview to 3 certain users (already sell something; online, offline, the users picked randomly)
<br> - Have ever sell the products before? How is it?
<br> - What kind of product do you sell?
<br> - How many variants of products that you sell?
<br> - How large the business is?
<br> - How do you save the product list? (using laptop, or book)

**Result of Interview**
<br> * 2/3 users sell their products through store and Instagram, while 1 user sells the products through marketplace
<br> * The products that they sell; (1) Clothes, (2) Handphone Accessories, (3) Oil for motorbike and cars
<br> * 2/3 users already have > 100 products, while 1 user only has 30 products
<br> * 2/3 users has developed their business 2 years ago (small-med business), while 1 user started the business since 6 months ago (small business)
<br> * 2/3 users has saved their product list using laptop (excel app, or gsheet), while 1 user listed down the products in the book
<br> * Based on the result, multiple products feature can be useful for some users.
<br> User will use bulk upload, if:
<br> - They want to add a lot of products to the platform at once
<br> - They already have the item list in spreadsheet file (excel)

**User Persona**
<br> - >18 years old
<br> - User has started the business (might be online; in another platform, or offline)
<br> - User has a lot of product catalogue in excel sheet
<br> - User would like to expand the business (small-mid business)
<br> - User understand the tech; can learn and adapt the tech

**User's Problem in Real Case**
<br> Aldi has developed his fashion business through Instagram since 2 years ago. Currently, the number of products in his shop has reached > 200 clothes, and sells more than 600 clothes per month. Due to high demand, Aldi wants to expand his business in another platforms.
<br><br> Now, he wants to try the instant online store platform; Sirclo.
While setting up his store, he would like to add products to the platform. He has to move his product; one by one; from excel to CMS platform.
<br><br> For now, Aldi doesn't have an admin yet, and must divide his time to manage his business.
He hopes that he can add all of the products quickly at once.

**User's Pain Point**
<br> - Needs a lot of time to add multiple products, especially when there are so many products that need to be added
<br> User has to add all of the products one by one.
<br> - Needs time to change the details from several products
<br> User has to find the product from the product list, and change the detail one by one.

**User Requirement**
<br> - Provide a way to add multiple items at once
<br> - Provide a way to notify user whether the adding process would be successful or not

**Desk Research**
<br>Tokopedia
<br> There are 2 ways adding products to the platform; Add product, or Add at once
When user chooses "Add at once", user can upload the products in spreadsheet file (.xlsx)
<br> There is spreadsheet format, so user can download the format, and fill the format based on the data.
<br> Max. rows of product that can be add in 1 file: 150 rows (To prevent the error potential)

<br>
<br>
Shopify
<br> Shopify provides 2 ways to add the products to the platform; "Import" or "Add product"
<br> When user chooses "Import", user can choose file, and upload the file (.csv)
<br> There is a sample CSV template to see an example of the format required

**User Flows**
<br> Case 1: 
<br> User would like to add multiple products at once to the system. Assume this is the first time for him. The products can be added successfully. 
<br> Steps:
- User chooses “Product” menu
- User clicks “Add Product”, then clicks “Multiple Products”
- User downloads the template 
- User fills the values using the template, and reviews the values
- User clicks “Choose File”, then selects the file
- User clicks “Upload”
- User waits the uploading process
- User sees the uploaded result 
- The products have been added to the system

<br>
<br> Case 2: 
<br> User chooses the wrong format file. Assume that the user already has the file with the correct template, but the user chooses another file (mistakenly chooses the file). 
<br> Steps:
- User chooses “Product” menu
- User clicks “Add Product”, then clicks “Multiple Products”
- User fills the values using the template, and reviews the values
- User clicks “Choose File”, then selects the file
- User clicks “Upload”
- Due to incorrect format type, user gets the error message: “Wrong file extension. Please upload the .csv, .xlsx file.“
- User chooses the correct file 
- User waits the uploading process
- User sees the uploaded result 
- The products have been added to the system

<br>
<br> Case 3: 
<br> User already downloaded the template, but he forgot to fill some values, and fill the values incorrectly. Instead of revising the file first, he uploads the file to the platform. 
<br> Steps:
- User chooses “Product” menu
- User clicks “Add Product”, then clicks “Multiple Products”
- User fills the values using the template
- User clicks “Choose File”, then selects the file
- User clicks “Upload”
- User waits the uploading process
- Due to missing values, user gets the error message: “Please fix incorrect values, then re-upload the file.“
- User reviews the incorrect and missing values 
- User revises the files
- User chooses the correct file 
- User waits the uploading process
- User sees the uploaded result 
- The products have been added to the system

**Prototyping URL**
https://invis.io/7CVK45Q4ZWS

