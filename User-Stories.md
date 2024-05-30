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
      - Business hours separated by day of the week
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