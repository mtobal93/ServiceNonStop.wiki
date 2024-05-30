## **Home Page**

As a user visiting the home page ('/'), whether signed in or not, I want to:

- See a header featuring the website logo, a search bar, and "Get Started".
- Be greeted by images, each with a button displaying a company's category which redirects to a search results page based on that query (e.g., HVAC, Electrician, Plumbing).
- View a section with cards showcasing recent reviews and added photos.
- See a section with cards representing different categories, each with relevant icons.
- Find a footer with additional information about the website, creatively linking to the developer's LinkedIn and GitHub profile.

If I am not signed in, there should be login and sign-up buttons that open modals. If I am signed in, I should see an icon for accessing and editing my profile and a notification icon.

**User Actions - Not Logged In**

As a user who is not signed in and on any page of the website, I want to see two buttons in the header from the home page:

- The "Log In" button should open a modal with fields for email and password.
  - Below these fields, there should be a "Log In" button.
  - Underneath the "Log In" button, there should be a footer text saying "New to Service Non Stop? Sign Up," where "Sign Up" is a link that changes the modal to the Sign Up form.

- The "Sign Up" button should open a modal with fields for First Name, Last Name, email, password, Zip Code (using the USPS API to get the city and state from the zip code).
  - At the bottom of the Sign Up modal, there should be footer text saying "Already a user? Log In," where "Log In" is a link that changes the modal to the Log In form.

After signing up, the modal should switch to a Welcome screen, prompting the user to personalize their account with options to upload a profile photo and add a phone number. There should be "Save and Continue" and "Skip" buttons.

- If the user selects "Upload a Photo," a small image upload modal should appear.
- Clicking "Save and Continue" or "Skip" should redirect the user back to the index page.

**User Actions - Logged In**

- As a user, from any page on the site, I should be able to click my profile picture in the upper right corner of the header and from that dropdown, either select "About Me" or "Log Out."
  - If I select "About Me," I should be redirected to a page displaying my profile picture, name (with last name initial), location, number of work orders, number of reviews, and number of photos.
    - Below the profile overview, there should be a link to "Reviews."
      - Clicking "Reviews" will redirect me to a feed of my reviews in order, with "Edit" and "Delete" buttons on each review card.
    - Below the profile overview, there should be a link to "Photos."
      - Clicking "Photos" will redirect me to a page similar to the All Images page, listing all my photos with a "Delete" button for each photo.
    - The right side of the page should function as a personal activity feed, listing reviews and photo additions sorted by creation date (using JS helper functions in React to format the cards).
  - If I select "Log Out," my current user session will be closed, and I will be redirected to the index page.

## **Companies**

**Users should be able to view a company:**

- As a user, when I select a company page, I want to be redirected to that page and view:
  - Within the photo header:
    - Company's Name
    - Average star rating and number of reviews
    - Price category (if available)
    - Current day's business hours
    - "See all Photos" button, which opens a modal displaying all photos in a card format with an "Add Photos" button.
  - Within the main body on the left, there will be:
    - "Write a Review," "Add Photo," and "Share" buttons
    - "About the Company" section with the Company's description
    - "Location & Hours" section:
      - Map snapshot with address and "Get Directions" button
      - The Company's business hours, separated by day of the week
    - "Amenities and More" or "Services Offered" section
    - "Reviews" section with reviews sorted chronologically, including:
      - Reviewer's photo
      - First and last name
      - City and state
      - Number of reviews posted, and number of photos uploaded
      - Stars (tools) given and date of review
      - Review text
      - Images (if uploaded)
  - Within the right side body (which will stick as the user scrolls down the page using JS sticky), there will be:
    - Link to website
    - Phone number
    - "Get Directions" with address

**Users should be able to add a company if signed in:**

- As a signed-in user, there should be an "Add a Company" link in the "Get Started" dropdown, which redirects to the Add a Company form with the following fields:
  - Company Name
  - Company Address
  - City
  - State
  - Zip/Postal Code
  - Description
  - Category: Dropdown
  - Price: Dropdown, Optional
  - Hours:
    - Checkboxes for each day
      - If a checkbox is selected, open and close time fields are enabled for that day
  - Company Email: Optional
  - Website: Optional
  - Company Phone Number: Optional
  - Main Image: At least one required
  - "Add Company" Submit Button
    - When clicked, the form submits and redirects to the new Company page
  - "Cancel" Button
    - When clicked, all fields are cleared

**Users should be able to edit and delete their own created company:**

- As a signed-in user, there should be a "Manage Company" link in the "Get Started" dropdown, which redirects to the Manage Company's page with a card for each comapny, including Edit and Delete buttons.
  - When I click on "Edit," I am redirected to an Edit Company page with a form that says "Update Company" and the following fields:
    - Name
    - Address
    - City
    - State
    - Zip/Postal Code
    - Description
    - Category: Dropdown
    - Price: Dropdown, Optional
    - Hours:
      - Checkboxes for each day
        - If a checkbox is selected, open and close time fields are enabled for that day
    - Comapny Email: Optional
    - Website: Optional
    - Phone Number: Optional
    - Main Image: At least one required
    - "Update Company" Submit Button
      - When clicked, the form submits and redirects to the updated company page
    - "Cancel" Button
      - When clicked, all fields are cleared
  - When I click on "Delete," I am prompted with a modal to confirm the deletion of the company.

## **Reviews**

**Users should be able to view all reviews on a company:**

- As a user, whether logged in or not, when I navigate to a specific company's page, I want to see all reviews for the company listed from most recent to least recent. Each review should include:
  - Author's name
  - Author's location
  - Author's profile picture
  - Star rating (Tools)
  - Review date
  - Review text
  - Review images

**Users should be able to write reviews for Companies:**

- As a user, there should be a "Write a Review" button on a company page just below the photo header. When I click on it, I want to be redirected to a page with a form containing:
  - Star rating (Tools)
  - Review text
  - Attach photos (only if logged in)
  - Submit button labeled "Post Review"
  - If I click "Post Review":
    - If I am not signed in, I want to be prompted with a Log In modal before my review can be posted.
    - If I am signed in, I want my review to post and then be redirected to the Company's page at the anchor point for my review.

**Users should be able to edit and delete their own reviews:**

- As a signed-in user, I should have a profile button dropdown. When I click on the "About Me" option, I want to be redirected to my profile page where I can view my public profile. When I click on "My Reviews," I should be:
  - Redirected to a page listing all my reviews with "Edit" and "Delete" buttons for each review.
    - If I click "Edit," I want to be redirected to an "Edit Review" page with a form labeled "Update Review" containing:
      - Star rating (Tools)
      - Review text
      - Edit photos
      - Submit button labeled "Update Review"
      - Cancel button that clears all fields
      - Submit button that submits the form and redirects me to my updated review on the company page
    - If I click "Delete," I want to be prompted with a modal to confirm my deletion of the review, including a subheader explaining that this will delete images as well.

## **Images**

**Users should be able to view all images on a company:**

- As a user, whether logged in or not, when I navigate to a specific company page and click on "See All Photos" within the Photo Header, I want a modal to pop up displaying all images for the company, sorted from most recently added to least recently.

**Users should be able to add images for company:**

- As a user, there should be an "Add Photos" button in the top right corner of the company's photo modal.
  - When clicked, this button should redirect me to a page where:
    - There is a header with the company name and an "Add Photos" header.
    - Below this header, there is a link to view all photos.
    - I can browse the files on my current device and add an image. (Need to implement functionality for uploading images from the device.)
    - If at least one image is added to the upload queue, a thumbnail of that image will appear, including a delete icon to remove the image if desired.
    - To add more images, the browse button is located in the lower left corner, and the upload button is in the bottom right.
      - If I am not logged in, a login modal will appear.
      - If I am logged in, I will be redirected back to the company's photos page after adding photos.

**Users should be able to add images to reviews:**

- As a signed-in user, while writing or editing a review:
  - The review page should have an "Attach Photos" button below the review text.
    - Upon clicking this button, I can browse the files on my current device and add an image. (Need to implement functionality for uploading images from the device.)
    - If at least one image is added to the upload queue, a thumbnail of that image will appear, including a delete icon to remove the image if desired (this delete icon will not trigger a confirmation modal).
    - To add more images, the browse button is located in the lower left corner, and the upload button is in the bottom right.
    - After uploading, I will be redirected back to the company page at the anchor point for my review.

**Users should be able to delete their own uploaded images:**

- As a signed-in user, there should be a profile button dropdown. When I click on the "About Me" option, I should be redirected to my profile page where I can view my public profile. When I click on "My Photos," I should:
  - Be redirected to a page similar to the All Images page, listing all my photos with a delete button for each photo.
    - If I click on "Delete," I want to be prompted with a modal to confirm the deletion of the photo.
    - The modal will close upon deletion.

## **Searches and Filters**

**Users should be able to search by name, category, and filter by price:**

- As a user, I want to be able to type in a search bar or select categories to find matching companies. 
  - From the search results page, I want to be able to filter by Price, and Category in the left sidebar, and the page will refresh with the appropriate filters.
  - In the main body of the results, I want to see individual company cards that include:
    - A picture, the name, average stars, number of reviews, tags, and the most recent review. When I click anywhere on the card, I want to be redirected to the company's page.
  - The main body should display at most 10 cards by default, with page navigation buttons for more results.

## **Bonus: Request Services / Bookings**

**Users should be able to view Requested Services:**

* As a signed-in user, I should have a profile button dropdown. When I click on the "About Me" option, I want to be redirected to my profile page where I can view my public profile. When I click on "My Requested Services,” I should be able to view all services I have requested.

**Users should be able to add a Request Service if signed in:**

* As a user, there should be a “Request Service”  button on a company page just below the photo header. When I click on it, I want to be redirected to a page with a form containing:

    * User Name
    * Address
    * City
    * State
    * Zip/Postal Code
    * Description
    * Urgency Dropdown
    * Email
    * Phone Number
    * “Request Service” Submit Button
        * When clicked, the form submits and redirects to the Company page
    * "Cancel" Button
        * When clicked, all fields are cleared

**Users should be able to edit and delete their Requested Services:**

* As a signed-in user, I should have a profile button dropdown. When I click on the "About Me" option, I want to be redirected to my profile page where I can view my public profile. When I click on "My Requested Services,” I should be:
    * Redirected to a page listing all my Requested Services with "Edit" and "Delete" buttons for each review.
        * If I click "Edit," I want to be redirected to an "Edit Requested Service Page” page with a form labeled "Update Requested Service” containing:

            * User Name
            * Address
            * City
            * State
            * Zip/Postal Code
            * Description
            * Urgency Dropdown
            * Email
            * Phone Number
            * Submit button labeled "Update Requested Service”
            * Cancel button that clears all fields
            * Submit button that submits the form and redirects me to my updated Requested Service on my Requested Services listing page
        * If I click "Delete," I want to be prompted with a modal to confirm my deletion of the Requested Service.


## **Bonus: Google Maps**

**Users should be able to see business locations on Google Maps.**

- As a user, when I am on a company page, I should be able to see:
  - A small Google Maps map with a waypoint for the business, located to the left of the business hours.
    - Below this map, the business address will be displayed.
    - (Optional) A "Get Directions" button that, when clicked, redirects me to Google Maps
