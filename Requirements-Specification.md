# Plastic Oceans Requirements Specification

[Link to our Google document](https://docs.google.com/document/d/1Q80rQk6dJSGOAmR40y1QH9cfh5pEuN0Yd9d1vPFLRlM/edit?usp=sharing) that formats the following in tables for greater readability.

### General
* The application should automatically be displayed to fit the screen with correct dimensions on both desktop and mobile platforms.
     * The user is considered to be using a mobile device if their screen width is less than or equal to 700 px (**see Figure 1.a**).
     * The user is considered to be using a desktop device if their screen width is more than 700 px (**see Figure 1.b**).
* Has a database that stores user information and credentials that the application can securely access when making requests.
* The User Profile is always accessible via the user icon on the top right corner.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Mobile.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Mobile.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Web.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Web.jpeg" hspace="10" height="250px"/></a>
</p>
<p><em><b>Figure 1.a & 1.b.</b> Mobile view versus the desktop view of our application. All key navigation is present in both views.</em></p>

### Opening Screen
#### Features:
* This screen contains two buttons  (**see Figure 2**):
    * Sign Up Button - Takes the user to the Sign Up Screen
    * Sign In Button - Takes the user to the Sign In Screen

#### Page Access:
A user who is already signed in should not be able to access this screen and should instead be redirected to the Discovery screen.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Opening.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/New%20Opening.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 2.</b> What the user sees when they first open the application.</em></p>

### Sign Up Screen
#### Features: 
* Should contain 7 text fields:
    * first name (required)
    * last name (optional)
    * username (required)
    * email address (required)
    * location (optional)
    * password (required); input is displayed as dots/asterisks to protect the user’s data and to provide privacy. 
    * password confirmation (required); input is displayed as dots/asterisks to protect the user’s data and to provide privacy. 
* Each text field has a corresponding label that denotes what type of information the text field accepts.
* Submit button that allows a new user to submit their form data to the database to be stored (initially shown as greyed out and disabled).
* “Already have an account?” link will be listed below the sign up form and submit button that gives the user the option to navigate to the Sign In Screen if they already have an account.
* **See Figure 3 for an in-depth look at the design details.**

#### Functionality: 
* Users will be able to interact with all text fields and supply their information to satisfy the requirements outlined in the errors section below. Once they’re finished filling out the form, they will be able to interact with the submit button in order to submit their information. 
     * Submit button is enabled and brightly colored to demonstrate to the user that the form is submittable.
     * Submit button is disabled and colored grey to demonstrate to the user that the form cannot be submitted in its current state. 
* This form will monitor for all of the errors below and prevent users from submitting an inappropriately filled out form. 

#### Errors: 
* First name text field is left blank.
* First name text field contains numbers.
* Last name text field contains numbers.
* Improperly formatted email (should be in a format like name@domainname.edu) provided in email text field.
* Username text field is left blank.
* Username is already in use (check against database of user data).
* Username text field input is greater than 20 characters.
* Email text field is left blank.
* Email is already in use.
* Password text field input has fewer than 8 characters.
* Password text field is left blank.
* Password confirmation text field is left blank.
* Password confirmation text field does not match password text field.

#### Submit Success: 
* A new user should be able to create new account when they press the submit button and all required text fields specified above have been filled out following our specified criteria. The user will be redirected to the Discovery screen after submitting the form.

#### Submit Failure: 
* A user will not be able to create an account if the sign up form contains any of the errors listed above. Errors must be fixed in order to successfully submit the form. 
* If errors occur with the content they are entering in the text fields, an appropriate error should be displayed below the text field in a darker red font color and a smaller font size. This error text should be a real-time update and be displayed as the user types without the need to click submit to see the errors. 

#### Page Access:
* Signed in users cannot access the sign up form and will be redirected to the Discovery screen instead.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Sign%20Up.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Sign%20Up.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 3.</b> The sign up form for our application.</em></p>

### Sign In Screen
#### Features: 
* Should contain 2 text fields:
    * Text field for email address (required)
    * Text field for password (required); input is displayed as dots/asterisks to protect the user’s data and to provide privacy. 
* Each text field has a corresponding label that denotes what type of information the text field accepts.
* Submit button (initially shown as grey and disabled) with the label “submit”.
* “Forgot your password?” link below the sign in form allows a user to reset their password if they forgot it.
* “Don’t have an account?” link will be listed below the sign up form and submit button that gives the user the option to navigate to the Sign Up Screen if they don’t have an account.
* **See Figure 3 for an in-depth look at the design details.**

#### Functionality: 
* Users will be able to interact with all text fields and supply their information to satisfy the requirements outlined in the errors section below. Once they’re finished filling out the form, they will be able to interact with the submit button in order to submit their information. 
     * Submit button is enabled and brightly colored to demonstrate to the user that the form is submittable.
     * Submit button is disabled and colored grey to demonstrate to the user that the form cannot be submitted in its current state. 
* This form will monitor for all of the errors below and prevent users from submitting an inappropriately filled out form. 

#### Errors:
* Email address text field is left blank.
* Password text field is left blank.

#### Success: 
* Users who supply the correct email address and password will be able to sign into our application. As soon as the submit button is clicked, the system should find the appropriate data and log the user in with their relevant information displayed throughout the website. The user will be redirected to the Discovery screen after submitting the form.

#### Failure: 
* Users who supply the incorrect login credentials or who fill out the form incorrectly will not be able to sign into our application.
* If errors occur with the content they are entering in the text fields, an appropriate error should be displayed below the text field in a darker red font color and a smaller font size. This error text should be a real-time update and be displayed as the user types without the need to click submit to see the errors. 
* To protect privacy, if either the email is invalid or password is incorrect, it will display a generic error that one of the fields is incorrect to prevent users from trying to guess someone’s password or email.

#### Page Access:
Signed in users cannot access the sign in form and will be redirected to the Discovery Screen instead.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Sign%20In.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Sign%20In.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 4.</b> The sign in form for our application.</em></p>

### Logout Screen
#### Features: 
* An enabled button that has a label of “logout”.
     * Desktop view: displayed as the last item in the hamburger menu for easy access (**see Figure 1.b**).
     * Mobile view: displayed as the last item within the settings page as mobile users rarely log out of their applications (**see Figure 20.a**). 

#### Functionality: 
* Once the logout button is clicked the user is then redirected to the sign in screen and the user is no longer logged in our application.

#### Success: 
* When the user clicks the logout button, they are completely signed out of our application. The user’s data is no longer displayed within the application and their session has ended.

#### Failure: 
* If a user clicks the logout button and they’re already logged out, they will simply be redirected to the sign in screen. Since the user has already been signed out, the system will not be required to clear any data for the user because they’ve already been signed out.

#### Page Access: 
* Signed out users cannot access the logout screen and will be redirected to the sign up form instead. 


### Forgot Password Screen
#### Features:
* Should contain 2 text fields:
* Username text field
* Email text field
* Both of the text fields do not require input, but the user must provide input to at least one of the fields in order to submit a lost password request. 
* Submit button (initially shown as grey and disabled).
* **See Figure 5 for a more in-depth look of the design details.**

#### Functionality: 
* With one of the fields filled out of their choosing, the submit button will be enabled and once the user clicks it, they will then be sent an email with a link to reset their password.

#### Errors: 
* Both text fields are left blank (only one text field must be filled in order to request a lost password, not both).
* Either an invalid username or email is provided that is not stored in the database.

#### Success:
* When the user clicks the submit button they will be sent an email with a link to reset their password. Clicking on this link will bring them to the Reset Password Screen.

#### Failure: 
* Users who supply the incorrect credentials or fill out the form incorrectly will not receive an email and will be unable to reset their password.
* If errors occur with the content they are entering in the text fields, an appropriate error should be displayed below the text field in a darker red font color and a smaller font size. This error text should be a real-time update and be displayed as the user types without the need to click submit to see the errors. 
 
<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Forgot%20Password.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Forgot%20Password.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 5.</b> What a user will see when they forgot their password.</em></p>

### Reset Password Screen
#### Features:
* Will contain 2 text fields:
     * New password text field (required)
     * Confirm new password text field (required)
* “Reset” button.

#### Functionality:
* Displays password inputs as dots/asterisks to protect the user’s data and to provide privacy. 
* Reset button submits the lost password request.

#### Errors:
* An error message is displayed in the following situations:
* Password and confirm password fields do not match
* Password and confirm password fields are left blank

#### Success:
* The user database is updated with the new password when matching input is supplied to both the new password and confirm new password text fields.
* The user is then able to log in with the new password.

#### Failure:
* The user database is not updated with the new information and the user will not be able to log in with their new password.
* If errors occur with the content they are entering in the text fields, an appropriate error should be displayed below the text field in a darker red font color and a smaller font size. This error text should be a real-time update and be displayed as the user types without the need to click submit to see the errors. 

#### Page Access: 
* This page cannot be accessed by users who do not already have an account or who are not logged in; they will be redirected to the Sign In Screen.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Reset%20Password.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/Reset%20Password.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 6.</b> What the screen looks like when a user resets their password.</em></p>

### Navigation Bar
#### Features:
* The navigation bar a component will ALWAYS contain the following enabled links when a user is signed in:
     * “Discovery” + World Icon
     * “Footprint” + Footprint Icon
     * “Quizzes” + Question Mark Icon
* The navigation bar should be displayed fixed across the screen, changing depending on the type of device that is used:
     * Desktop view: the navigation bar will be displayed across the top of the screen and will responsively resize with the screen resolution to always remain visible (**see Figure 1.b**).
          * A hamburger menu icon will also be displayed in the left corner of the navigation bar, before the name “Plastic Oceans,” to display a sub menu that includes links to the current user’s profile and account settings as well as a button to log out of the application.
          * This navigation bar replaces the mobile navigation bar when the width of the current screen becomes bigger than 700 px.
     * Mobile view: the navigation bar will be displayed across the bottom (**see Figure 1.a**).
          * Additionally, this view will have a top bar, that is fixed, that includes the page title (either Discovery, Footprint, or Quizzes) along with a user icon (simple icon of a person) aligned to the right that links to the user’s profile information.
               * There will also be a “back” icon in the left hand corner of this bar that will redirect the current user to the previous screen they were on. 
          * This navigation bar replaces the desktop navigation bar when the width of the current screen becomes smaller than or equal to 700 px.
* The desktop navigation bar should accommodate at maximum 3 links that are right aligned with the Plastic Oceans logo left aligned.
* The mobile navigation bar should accommodate at maximum 3 tabs that are equally spaced within the bar.

#### Functionality:
* The section the user is currently viewing should be a darker color on the navigation bar than the other sections, indicating that section has been selected. 
* The user should be able to select different sections of the navigation bar by clicking on it. The application will transition to that section, that section will be selected on the navigation bar, and the previously selected section should be unselected.
     * Clicking on the Discovery button will take you to the Discovery Screen.
     * Clicking on the Footprint button will take you to the Footprint Screen.
     * Clicking on the Quizzes button will take you to the Quizzes Screen.
* If a user clicks on a tab that they’re already viewing, the user will then be redirected to the home page of that tab:
     * Discovery tab: this page will be the table view of the list of maps that the user can choose from to view.
     * Footprint tab: this page will be the signed in user’s footprint, which includes the details about their current footprint, their average footprint, and their active pledges.
     * Quizzes tab: this page will be the table view of the list of quizzes that are currently available for the user to take.


#### Success: 
* When a signed in user clicks a link/tab they will be able to successfully navigate to the appropriate page for that link/tab as outlined above in functionality.  

#### Failure: 
* If a user is signed out:
     * Mobile view: None of these tabs will be displayed to them. Instead these tabs will be replaced with tabs for:
          * Sign Up
          * Sign In
     * Desktop view: The links will still be displayed, but all content in the hamburger menu will be replaced with an error stating:
          * “Please sign up or sign in to view this content.”
               * “Sign up” or “sign in” will link to the appropriate screens.
          * Clicking on any of the three links in the navigation bar will immediately redirect the user to the Sign In Screen, prompting the user to sign in before viewing content.
* If a user signs out and happens to leave another tab open where it “looks” like they’re still logged in, they will be redirected to the sign in page if they try to interact with ANY element on the page. The appropriate buttons will be displayed in their navigation bar or hamburger menu as outlined above. 

#### Access: 
* The Discovery, Footprint, and Quizzes tabs are only visible when users are signed in.
* The Sign Up and Sign in tabs are only visible when users are signed out.
* These tabs will never be displayed at the same time; one is always chosen based on the current user’s signed in/out state.

### Tabs Bar
#### Features:
* Each tabs bar will contain always contain at maximum 2 tabs displayed horizontally across the page with their specific headings. These are equally spaced within the bar (**see Figures 9 & Figures 15 for examples of the Tabs Bar**).

#### Functionality:
* When a tab is clicked, the corresponding component will open up below the tab
* The currently selected tab should be indicated with a small arrow below it.
* The tab the user is currently on will be disabled, preventing users from navigating to the tab they are already on. The other tab will remain enabled. 
* Details for how each tab bar functions is provided in the functionality of those respective screens in their respective tables below. These tab bars are located on the following pages:
     * Individual map pages that a user views after clicking on a particular map from the Discovery Screen’s homepage table. 
     * The Footprint Screen’s home page.

#### Success: 
* When a signed in user clicks a tab they will be able to successfully navigate to the appropriate page for that button.

#### Failure:
* If the user clicks on a tab they are currently on, the page will not refresh the user’s page and nothing will happen.

#### Access:
* If a user is not signed in, there will be no tab bars visible elsewhere in the application.

### Discovery Screen
#### Features:
* This section should contain a table with 2 clickable buttons allowing access to different sub-features:
     * “Ocean Gyres”
     * “Marine Debris”
* When entering the Discovery Screen, neither button should be selected and a world map should be displayed above the table view.
* **See Figure 7 for a more in-depth look of the design details.**

#### Functionality:
* Clicking on the “Ocean Gyres” button should redirect the user to the Ocean Gyres Screen.
* Clicking on the “Marine Debris” button should redirect the user to the Marine Debris Screen.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-25.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-25.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 7.</b> The initial screen shown when visiting the discover section. Immediately shows users the types of maps they can visit to see learn more about marine debris and where it accumulates on a global scale.</em></p>

### Discovery / Ocean Gyres Screen
#### Features:
* This section should contain a scrollable world map zoomed into a general location centered over the Pacific Ocean, as this contains the largest garbage patch.
* There should be 5 clickable garbage patches in the ocean, which are represented by small icons of plastic debris inside dotted ovals:
     * Indian Ocean Gyre
     * North Pacific Ocean Gyre
     * South Pacific Ocean Gyre
     * North Atlantic Ocean Gyre
     * South Atlantic Ocean Gyre
     * See this link for more details on general locations: https://www.sciencelearn.org.nz/system/images/images/000/000/773/full/Map-of-ocean-gyres20160203-5318-1qufgnt.jpg?1522296740
* In mobile view: a back arrow should be placed at the top left corner of the screen.
* **See Figure 8.a and 8.b for a more in-depth look of the design details.**

#### Functionality:
* Clicking on a garbage patch will open up a tooltip containing the following details:
     * The name of the garbage patch.
     * “Details” button.
* Clicking on the “Details” button will open up a Garbage Patch Screen titled with the name and information of the corresponding garbage patch.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Discovery Screen.    

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-18.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-18.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-15.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-15.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 8.a and 8.b</b> The screen shown when visiting the Ocean Gyres map. Shows the users a world map with each of the 5 garbage patches depicted by a cluster of plastic waste.</em></p>

### Discovery / Ocean Gyres / Garbage Patch Screen

#### Features:
* This sections should contain a Tabs Bar with 2 clickable tabs allowing access to different subfeatures:
     * “Facts”
     * “Effects”
* The “Facts” tab is automatically selected when the user first loads the page and is defaultly disabled.
* A map zoomed into the specific garbage patch the user previously clicked on should be placed above the tabs.
* The map should show visuals of the different ocean currents around the garbage patch. 
     * See this link for more details on how this should be displayed: https://www.sciencelearn.org.nz/system/images/images/000/000/773/full/Map-of-ocean-gyres20160203-5318-1qufgnt.jpg?1522296740
* In mobile view: a back arrow should be placed at the top left corner of the screen.
* **See Figure 9.a and 9.b for a more in-depth look of the design details.**

#### Functionality:
* Clicking on the “Facts” tab will show the facts of the specific garbage patch selected by the user. The image above the Tabs Bar remains the same.
     * “Facts” tab becomes disabled when clicked on and the “Effects” tab becomes enabled.
* Clicking on the “Effects” tab will show the effects of the specific garbage patch selected by the user. The image above the Tabs Bar remains the same.
     * “Effects” tab becomes disabled when clicked on and the “Facts” tab becomes enabled.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Discovery / Ocean Gyres Screen.
* If a user selects the same tab in the Tabs Bar that they’ve already selected, the page does not refresh.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-20.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-20.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-26.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-26.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 9.a and 9.b</b> The screens shown when clicking on the details button of the tooltip on the Ocean Gyres map. Users can see both facts about a particular garbage patch and its impacts on environment, human health, and socioeconomics.</em></p>

### Discovery / Ocean Gyres / Garbage Patch / Facts Screen
#### Features:
* This section should contain textual facts about the corresponding garbage patch as well as pictures. These are pulled from government websites such as the National Oceanic and Atmospheric Association and displayed in a list-style.
     * Facts retrieved from: https://marinedebris.noaa.gov/discover-issue
* **See Figure 9.a for a more in-depth look of the design details.**

#### Functionality:
* Shares facts with the users about the extent of the different garbage patches in the world’s oceans. 

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.


### Discovery / Ocean Gyres / Garbage Patch / Effects Screen
#### Features:
* This section should contain textual facts about the corresponding garbage patch as well as pictures. These are pulled from government websites such as the National Oceanic and Atmospheric Association and displayed in a list-style.
* Effects retrieved from: https://marinedebris.noaa.gov/discover-issue
* **See Figure 9.b for a more in-depth look of the design details.**

#### Functionality:
* Shares the effects of garbage patches with the users and educates them on the detrimental effects these garbage patches can have on our ocean’s ecosystems. 

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.


### Discovery / Marine Debris Screen
#### Features:
* This section should contain a scrollable world map.
* The shorelines of countries should be lined with clickable circles containing numbers denoting the total number of plastics that have been collected from the respective area along the shoreline.
* Data is retrieved from: http://www.marinedebris.engr.uga.edu/newmap/
* In mobile view: a back arrow should be placed at the top left corner of the screen.
* **See Figure 10.a and 10.b for a more in-depth look of the design details.**

Functionality:
* Clicking on a circle should open up a tooltip containing the following information:
     * Total number of plastics that have been collected from that area + “pieces of plastic that have been collected:”
     * A list of the amount of each specific type of plastic that has been collected (e.g. “10 plastic bags”)
     * A “Close” button
* Clicking the close button in the tooltip will close the tooltip.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Discovery Screen.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-21.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-21.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-22.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-22.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 10.a and 10.b</b> The screen shown when visiting the Marine Debris map. Shows the users a world map with circles filled with numbers denoting the total amount of plastic debris that was found along shorelines and disposed of.</em></p>

### Quizzes Screen
#### Features:
* This section should contain a table with table cells that have clickable buttons allowing access to different levels of quizzes
* Each button will contain the following information:
     * The title of the quiz (e.g. “Level One Quiz”)
     * An icon of a location pin + the scope of the quiz (e.g. “Global”)
     * The ratio of questions answered correctly + “correct” if user has taken the quiz before and “Not Taken” if the user has not taken the quiz before
     * An arrow pointing to the right to denote that the quiz can be clicked on.
* **See Figure 11 for a more in-depth look of the design details.**

#### Functionality:
* Clicking on a button (e.g. “Level One Quiz” button) should open up the corresponding Question Screen titled with the name of the quiz (e.g. “Level One Quiz”) and the questions associated with that particular quiz.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-19.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-19.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 11</b> The initial screen shown when visiting the discover section and then clicking on the quizzes tab. Immediately shows users the types of quizzes they can take to test their knowledge about ocean plastics.</em></p>

### Quizzes / Question Screen

#### Features:
* Each Question Screen should contain the following information:
     * “Question” + current question number / total number of questions.
     * A text bubble containing the quiz question.
     * 3 buttons listed vertically, each containing a potential answer to the question, with only one being the correct answer.
     * A “Submit” button.
* In mobile view: a back arrow should be placed at the top left corner of the screen.
* **See Figure 12 for a more in-depth look of the design details.**

#### Functionality:
* Clicking on the submit button should bring the user to the Answer Screen which will contain information relevant to the current question and the user’s answer and whether or not they were correct.
* Only 1 out of the 3 answer buttons can be selected at a time, this way the user only submits one answer.
* The selected button will be disabled and brightly colored and the other buttons will still be enabled and colored grey.
* The “Submit” button will be disabled and colored grey until an answer button is selected, upon which it will become enabled and brightly colored.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Quizzes Screen.

#### Failure:
* Clicking on an answer button that is already selected will cause no change in the screen.
* Clicking on the “Submit” button when none of the answer buttons have been selected will cause no change in the screen.
* Navigating outside of the quiz while taking it will cause the user will have to start back at the beginning if they wish to take the quiz again.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-16.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-16.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 12</b> The initial screen shown when opening a quiz. The user is prompted to answer a specified number of questions that test their knowledge about ocean plastics.</em></p>

### Quizzes / Answer Screen

#### Features:
* The Answer Screen should contain the following information:
     * “Correct!” if the user selected the correct answer and “Incorrect!” if the user selected an incorrect answer
     * The user’s answer is always display, but “is not the right answer” is added if the user selected an incorrect answer.
     * The correct answer.
     * A “Next” button.
* In mobile view: a back arrow should be placed at the top left corner of the screen.
* **See Figure 13.a and 13.b for a more in-depth look of the design details.**

#### Functionality:
* Clicking the “Next” button will take users to Question Screen containing the next question if there are additional questions in the quiz. If there are no more questions in the quiz, users will be taken to the Results Screen.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Footprint Screen.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-17.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-17.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-23.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-23.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 13.a and 13.b</b> The screens shown after answering a quiz question either correctly or incorrectly. Both instances reveal why the rationale behind why the correct answer is right.</em></p>

### Quizzes / Results Screen

#### Features:
* The Results Screen should contain the following information:
     * “You got” + the number of questions the user answered correctly + “of” + the total number of questions + “questions correct!”
     * A “Done” button.
* **See Figure 14 for a more in-depth look of the design details.**

#### Functionality:
* Clicking on the “Done” button will take users to the Quizzes Screen to view more quizzes.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-24.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/FullSizeRender-24.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 14.</b> The screen shown after a user completes a quiz. Reveals how many questions they got right out of the total number they answered.</em></p>

### Footprint Screen

#### Features: 
* This section should contain a Tabs Bar with 2 clickable tabs allowing access to different sub-features (**see Figure 15.a & 15.b**):
     * “My Footprint”
     * “Active Pledges”

#### Functionality:
* When entering the Footprint Screen, the “My Footprint” tab is automatically selected.
* The My Footprint Screen should be displayed when the “My Footprint” tab is selected and the Active Pledges Screen should be shown when the “Active Pledges” tab is.
     * “My Footprint” tab becomes disabled when clicked on and the “Active Pledges” tab becomes enabled.
     * “Active Pledges” tab becomes disabled when clicked on and the “My Footprint” tab becomes enabled.
* If a user selects the same tab in the Tabs Bar that they’ve already selected, the page does not refresh.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-blockview.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-blockview.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-listview.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-listview.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 15.a & 15.b.</b> The screen shown when a user clicks on the "Footprint" tab. The screen is split into two sections, location and pledges, where the pledges can be viewed in two different ways: block (15.a) and list (15.b). No matter the view, all of the same infomation is displayed.</em></p>

### Footprint / My Footprint Screen
#### Features:
* This section contains the following subsections (**see Figure 15.a & 15.b**):
     * Location
     * Pledges
* The Location subsection contains the following:
     * “Location” followed by the user’s location type (i.e. “Urban City”).
     * A measurement of the user’s footprint calculated based off of the pledges that they sign (grams per week).
     * An average person’s footprint (grams per week).
* The Pledges subsection contains the following:
     * A horizontally scrollable list (default view: block) [**see Figure 15.a**].
          * Each list item should contain a pledge title, an image icon representative of the pledge, a brief text description of the pledge and an “Accept” button.
          * A vertically scrollable list (alternative view: list) [**see Figure 15.b**].
               * Each list item should contain a pledge title, an image icon representative of the pledge, a brief text description of the pledge and an “Accept” button.
     * A drop down menu with the title of “View” will allow the user to toggle the different views (block and list) for the pledges.
* In mobile view: a back arrow should be placed at the top left corner of the screen.

#### Functionality:
* The average for the user’s location is collected from a third party dataset.
* Calculating the user’s footprint when the user accepts a pledge:
     * Each pledge is associated with a measurement representing the weight of plastic that will be saved per day if the pledge is taken. This information is stored in our database (**see Figure 16**).
         * After accepting a pledge, a user can chose to share their pledge on social media (**see Figure 17.a & 17.b**). 
     * For every complete day a user has active pledges, the plastic weight measurements of each pledge will be totaled.
     * This total is subtracted from the average footprint. The resulting number is the user’s estimated footprint.
* Clicking on the View drop down menu will display two options, Block and List.
     * Clicking Block will display the pledges in a horizontally scrollable list (**see Figure 15.a**).
     * Clicking List will display the pledges in a vertically scrollable list (**see Figure 15.b**).
* Clicking on the Accept button on a pledge will remove it from the Pledges list and add it to the list under Footprint / Active Pledges Screen.
* If the user is logged in from multiple devices in different locations, then each device will have its corresponding location displayed separately.
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Footprint Screen.

#### Errors:
* If the user does not allow the application to use their location, a message will be shown under the Location subsection with the text “Please enable location services to access this feature.” The application will then be unable to access the user’s location and must perform without it.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.


<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-pickwaste.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-pickwaste.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 16.</b> The screen shown the is what is displayed as soon as a user accepts a pledge. They must then indicate how much waste they think they will avoid by taking that pledge.</em></p>

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-accept.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-accept.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-%20share.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-%20share.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 17.a & 17.b.</b> The screen shown occurs when a user is done inputting how much waste they will avoid. Once the pledge is accepted, they can choose to share it (17.a). By clicking on share (17.b), they can chose what social media platforms to share their accepted pledge to.</em></p>

### Footprint / Active Pledges Screen

####Features:
* This section should contain a vertically scrollable list with clickable list items (**see Figure 18.a**).
* Each list item should contain the following:
    * the name of the pledge
    * an icon representing the pledge
    * a short description of the pledge
    * a “Delete” button
    * a “Share” button
    * In mobile view: a back arrow should be placed at the top left corner of the screen.

#### Functionality:
* When the user clicks on one of the list items’ “Delete” button, a new dialogue box is opened and interaction with the rest of the page is disabled. It contains the following (**see Figure 18.b**):
     * Text saying “Are you sure you want to remove this pledge?”
     * A “Delete” button
          * Clicking on this button will remove the selected pledge from the Active Pledges list and add it back to the Pledges list under the My Footprint sub-feature.
     * A “Cancel” button
          * Clicking on this button will cancel the action and remove the dialogue pop-up box off of the screen.
* When the user clicks on one of the list items’ “Share” button, a new dialogue box is opened and interaction with the rest of the page is disabled. It will contain the following (**see Figure 17.b**):
     * Text saying “Which platforms do you want to share this pledge on?”
     * A list of platforms including Facebook, Twitter, and text message.
          * Clicking on any platform will redirect the user to that platform to confirm the message they will post, which will include the text: “I’m sharing my pledge name to help reduce plastic waste. Want to join me? *link to app*”
* For mobile view only:
     * Clicking on the back arrow in the navigation bar should bring the user back to the Footprint Screen.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.


<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-active.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-active.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-confirm%20delete.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/footprint-confirm%20delete.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 18.a & 18.b.</b> The screen shown after clicking on the "Active Pledges" tab. Also shows the dialogue box that pops up when a user attempts to delete a pledge.</em></p>

### User Profile
#### Features:
* The user profile should contain the following components (**see Figure 19**):
     * An image of the user (default user icon is displayed instead if the user has not added their photo)
     * Username
     * User location (City, State or City, Country)
     * User Level
     * Current footprint measurement
     * Number of pledges signed
     * A “Settings” button on the top right corner (represented as the gear icon)

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-main.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-main.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 19.</b> This is what a user's profile looks like. It displays their user name, location, and level. Additionally, their footprint and number of active pledges are shown.</em></p>

### User Profile / Settings

#### Features:
* The settings feature should contain the following fields (**see Figure 20.a**):
     * An image of the user (default user icon is displayed instead if the user has not added their photo)
     * First Name
     * Last Name
     * Username
     * User location (City, State or City, Country)
     * User Email
     * Password
     * Confirm password
     * A back button (displayed as an arrow on the top left)
     * A “Save” button
     * A "Logout" button

#### Functionality:
* Each of the fields listed above should be clickable.
* When an information field is clicked, the user should be able to edit that information.
* When the image icon is clicked the user will be prompted to select a photo from their device to change their profile image.
* When the back button is clicked, the user will be brought back to their User Profile and none of their changes will be updated in the user database.

#### Success:
* When the “Save” button is clicked, the new information will be updated in the user database.
* A pop up window will be displayed confirming to the user that their information has been saved (**see Figure 20.b**).
* A button with the text “Back to Profile” will be on the pop up window, which will take the user back to their updated profile when clicked.
* When the "Logout" button is clicked, the user's session will be terminated in the device that they're using and will be logged out.

#### Errors:
* An error occurs when the user tries to enter invalid information.
* When an error occurs, an error message will be displayed below the user information.
     * The message should say “Error: The following fields are invalid: “
     * A list of the fields that are invalid
     * A brief explanation as to why it is invalid
* Invalid information includes:
     * A username that is already in use
     * An email address that is already in use
     * A badly formatted email address (should be in a format like name@domainname.edu)
     * Username text field is left blank.
     * Username is already in use (check against database of user data)
     * First name is left blank
     * First name text field contains numbers.
     * Last name text field contains numbers.
     * Password is left blank
     * Password is not at least 8 characters
     * Password text field input has fewer than 8 characters.
     * Password text field is left blank.
     * Password confirmation text field is left blank.
     * Password confirmation text field does not match password text field.

#### Page Access:
* Only signed in users may access the information under this screen and will be redirected to the Sign In Screen if they’re not logged in.

<p align="middle">
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-settings.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-settings.jpeg" hspace="10" width="250px"/></a>
<a href="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-settingsconfirm.jpeg"><img src="https://raw.githubusercontent.com/lisakoss/plastic-oceans/master/imgs/mockups/new/profile-settingsconfirm.jpeg" hspace="10" width="250px"/></a>
</p>
<p><em><b>Figure 20.a & 20.b.</b> The settings for a profile contains all of the information from their initial signup that can be edited whenever the user chooses to. A popup box will occur (20.b) when the user saves their settings, alerting them that their information has been successfully updated.</em></p>

### Definitions
* Footprint
    * A measurement (grams / week) representing the severity of a person’s individual effect on the environment
* Ocean Gyres
    * A system of circulating currents in the ocean
* Navigation Bar
    * A clickable list where each item of the list is aligned horizontally; Each list item contains an icon and text title
* Garbage Patch
    * A cluster of plastic waste compiled in various parts of our oceans
* Marine Debris
    * Plastic objects in the ocean

