# User Stories

## User Auth

***Replace default README File***

**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project.

**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki. See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example.

***Replace default favicon File***

**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs.

**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator

***Deploy for the first time***

**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.

**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.

***Create About Links on the Home Page***

**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.

**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

***Sign Up Functionality***

**User Story**
As a User, I want to create an account so I can use the website.

**Acceptance Criteria**

- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)     
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] A message is displayed to the user indicating that the account has been created. (optional) - [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.

***Login Functionality***

**User Story**
As a User, I want to login with my previously created account so I can use the website. 

**Acceptance Criteria**

- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form.
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar.

***Error handling Complete***

**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application.

**Acceptance Criteria**

- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid.
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

***Logout Functionality Complete***

**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in
- [ ] The logged out user can log in with a separate account without issue.

***Demo Login Functionality Complete***

**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.

**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login” (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
- [ ] The user is redirected as if they successfully completed the Log In form.

***Auth Styling Complete***

**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided.

**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes.

**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.

## Events

***View (Read) Events***

**User Story**
As a non-verified and verified user, I want to be able to see the events offered through the web home page/splash in order for potential new users to see what is available. 

**Acceptance Criteria**
- [ ] see a home/splash landing page when accessing the website
- [ ] see login and signup buttons clearly displayed on navbar and possibly a signup button within the splash landing only when an unverified user accesses the app
- [ ] scroll down to see event offerings or push button to be scrolled to events
- [ ] non-verified users will not have access to each individual event page while verified users will have access
- [ ] on each individual event page, verified users will see a register button on the ticketing modal if not already registered for the event; if a user is registered, an unregister button will be shown

***Create Events***

**User Story**
As a verified user, I want to be able to create events to share with other users and invite them to my event. 

**Acceptance Criteria**
- [x] once verified, nav-bar will have switched from signup/login to verified users nav-bar which includes a create event button
- [x] clicking on the "add" button will take the verified user to a form to complete with necessary error handlers for required criteria in order to submit/create a new entry for the event.
- [x] non-verified users will not have any access to this form.
- [x] verified user will enter the title for the event along with selecting the category, location, start and end times, capacity limit, an image if possible, and a description for the event.
- [x] once all necessary inputs are fulfilled, the verified user can submit the form, in which the page will take the verified user to the home "/" page. all events will be categorized and according to what they were set as when the event was created, categorized by location


***Edit (Update) Events***

**User Story**
As a verified user, I want to be able to edit the events that I have created.  

**Acceptance Criteria**
- [ ] verified users will have access to the edit an event that they created through the popup modal on the homepage.
- [ ] edit and delete buttons will be visible under the heart button for verified users on their created events
- [ ] accessing the modal will show a form with all the current information rendered
- [ ] verified users will be able to alter event information to their pleasing and after the required input criteria are fulfilled, can submit the form which will close the modal and show the event with the updated information

***Delete Events***

**User Story**
As a verified user, I want to be able to delete the events that I have created. 

**Acceptance Criteria**
- [ ] verified users will be able to delete events that they created/own by pressing on the delete button on the homepage
- [ ] all owned/created events will be listed out for the verified users, which a button that allows the verified user will be displayed clearly next to each event
- [ ] verified users will click the "delete" button, which will keep the user on the same page but with and an updated list showing the event now deleted



## Tickets
***View (Read) Tickets***
**User Story**
As a verified user, I want to be able to see the tickets that I have registered for on the event page and on a user's ticket page. 

**Acceptance Criteria**
- [ ] verified users will see a "going" or "not going" on the event page along with a red "unregister" button shown on the ticket panel only if already going
- [ ] verfieid users will see the event name and image on the user's ticket page which can be navigated to by the navbar
- [ ] verified users will see the total number of events attending as well

***Register (Create) for Event (Ticket)***
**User Story**
As a verified user, I want to be able to register for the events offered on the app/website. 

**Acceptance Criteria**
- [ ] verified and non-verified users will see events posted on the home/splash landing page; verified users only can also access each individual event page
- [ ] verified users only will see a registration button for the event on the individual events page
- [ ] once a verified user accesses the registration modal, the user can select the quantity of tickets to purchase (if the purchase is necessary) and can submit their registration
- [ ] once registered, verified users will be taken back to the individual event page with an updated button


***Un-register (Delete) Ticket***
**User Story**
As a verified user, I want to be able to unregister for events. **Acceptance Criteria**
- [ ] verified users will be able to cancel events they are registered for through the tickets page
- [ ] next to each registered event, verified users will see a cancel button
- [ ] pressing cancel will land them on the same page with the event now removed