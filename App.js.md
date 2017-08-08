## On Document Ready
* hideNav() is run from operations-navbar.html or employees-navbar.html to hide the unused sidenavbar
* initFirebase()

***
## Functions
* Firebase Initialization
  * Initializes firebase using the appropriate keys
* localStorageCheck()
  * Returns true if HTML5 Local Storage is supported
  * Returns false otherwise
* progressBar(progressDiv, incrementVal)
  * progressDiv is the id of the progress-bar div
  * incrementVal is the percent value of how much the progress-bar should increase
  * Changes the values of a progress-bar when called
#### Register
* passCheck()
  * Changes elements based on whether or not passwords match up
  * Used in [Register.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Register.html)
* passMinCheck()
  * Changes elements based on whether or not password is at least 8 characters long
  * Used in [Register.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Register.html)
* createCompany()
  * Run when creating a company initially
  * Used in [Register.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Register.html)
  * userEmail saved in localStorage
#### Company Profile
* companyProfileCheck()
  * Run onKeyUp to determine if fields are filled, once all required fields have data then "Create Profile" button is enabled
  * Used in [Create-Company-Profile.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Create-Company-Profile.html)
* userProfileCheck()
  * Run onKeyUp to determine if fields are filled, once all required fields have data then "Add User Info" button is enabled
  * Used in [Create-Company-Profile.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Operations-Seats.html)
* createCompanyProfile()
  * Run when submitting company information and companyProfileCheck() passes
  * Saves # of company seats (default 25) and # of used seats (default 0)
  * Saves company information in firebase(company/companyID/info)
  * Saves current userID as firebase(company/companyID/mainUser)
  * Saves user data in firebase(company/companyID/users/uID) and firebase(user/uID)
  * Does this by using firebase update
  * Saves in localStorage the following:
    * companyName
    * companyKey
    * userID
* editCompanyProfile()
  * Only for Access Level 1
  * onClick
    * Enables all input fields
    * hides this button
    * shows Save Profile and Cancel Changes buttons
* cancelEditCompanyProfile()
  * Only for Access Level 1
  * onClick
    * Disables all input fields
    * hides this button and Save Profile button
    * shows Edit Profile button
* saveCompanyProfile()
  * Only for Access Level 1
  * onClick
    * Shows loading animation
    * Saves all inputs to their respective fields in firebase/company/"companyID"/info
    * If saved correctly then show a toast, save company name as localStorage["WYDuserCompanyName"] and hide loading animation
#### Company Seats
* getSeatedUsers()
  * Only for Access Level 1
  * Run to get all of the seated users within a company
  * Also includes the functionality for when the user needs to add people to seats and delete people from seats
* addUser()
  * Only for Access Level 1
  * Creates an account for the secondary user using a second initialized Firebase.
  * If successful, then closes Add Seated User Modal and opens Add Seated User Info Modal
* deleteUserButton()
  * Only for Access Level 1
  * Run when user clicks delete and pops up the delete icons for each seated user except the main
* hideDeleteUserButton()
  * Only for Access Level 1
  * Run when user clicks delete again and hides the delete icons
* addUserInfo()
  * Only for Access Level 1
  * Run to save a new seated user's information
#### Company Jobs
* getActiveJobs()
  * Run when initially landing on Operations-jobs page
  * Shows all current active jobs
  * If Access Level < 3, shows "Add Job" and "Switch" Buttons
  * Queries Firebase and creates a table of all active jobs
    * Column 1 is the job name
    * Column 2 is the job number
    * Column 3 is an icon that opens a modal that shows more information
* switchJobView()
  * Only for Access Level < 3
  * Switches the main view between Active and Inactive Jobs when clicked
  * When run, queries Firebase and creates a table
  * May cause lots of data poll later on
* sortJobsTable(n)
  * n is the column number that is being sorted. Ex: sortJobsTable(1) for Job Number Column
  * Sorts the specific column of the table header that is clicked
  * Only works for Job Name and Job Number Columns
* addJobButton()
  * Only for Access Level < 3
  * Run when the "Add Job" button is clicked on main page
  * Unhides the Add Job Inputs Div and hides this button
* confirmAddJobButton()
  * Only for Access Level < 3
  * Run when "Add Job" button is clicked to save everything in the inputs to Firebase
  * If successful, Runs cancelAddJobButton() and adds the Job to the View Table
* cancelAddJobButton()
  * Only for Access Level < 3
  * Hides the Add Job Inputs Div, the Additional Contacts Header, and unhides the Add Job Button
  * Sets all of the Add Job Inputs Div inputs to "";
* addJobContactButton()
  * Only for Access Level < 3
  * Run when "Add Contractor Contact" Button is clicked
  * Unhides the Additional Contacts Header
  * Adds the name and number inputs to the "add-contacts" div
* viewJob()
  * Run when the "View More" icon is clicked in the same row as a job in the table
  * Pops up a modal that fills in all information needed for a job
  * Automatically adds input fields for the appropriate amount of Contractor Contacts
* dismissViewJobModal()
  * Run when the View Job Modal loses focus
  * Resets the modal to it's initial state
* editJobButton()
  * Run when the "Edit Job" button on the modal is pressed
  * Enables all inputs and shows the save, delete, and cancel buttons
* deleteJobButton()
  * Run when "Delete Job" button is clicked after trying to edit a job
  * Pops up a confirm alert and if TRUE then removes the job from firebase
* saveJobButton()
  * Run when the "Save Job" button is clicked after trying to edit a job
  * Saves all inputs to the appropriate places in Firebase
#### Report Templates
* viewTemplates()
  * Run when the Template page is loaded
  * In the Template View Div, places a button for each Template Name
  * When the button is clicked, a modal is opened that views all of the template fields
* dismissViewTemplateModal()
  * Run when the Template modal loses focus
  * Closes and clears the modal
* editViewTemplate()
  * Run when the Edit Template button is clicked in the modal
  * Hides the Template title and unhides an input with that name
  * Enables all current inputs
  * Unhides the "Add New Line" button for the modal
* saveViewTemplate()
  * Run when the Save Template button is clicked in the modal
  * Re-saves everything to Firebase
  * Removes the old copy of the template name
* deleteViewTemplate()
  * Run when the Delete Template button is clicked in the modal
  * Removes the template from Firebase
* newReportTemplate()
  * Run when the New Template button is clicked
  * Unhides the New Template Card and everything in it
* newLineReportTemplate()
  * Run when the New Line button is clicked in the New Template Card
  * Creates and adds in a div that contains all the new input fields for a new section
  * Creates a toggle that hides/shows the following for a template field
    * Title
    * Work Performed
    * Cost Code
* newModalLineReportTemplate()
  * Run when the New Line button is clicked in the modal
  * Same as newLineReportTemplate() function, but adds the div to the modal
* saveNewReportTemplate()
  * Run when the Save New Template button is clicked
  * Saves everything to Firebase
* cancelNewReportTemplate()
  * Run when the Cancel New Template button is clicked
  * Closes the New Template card and clears all fields for next use

***

### Useful Scripts that can be used on ANY page when Logged In
* getUserData()
  * Run when user data needs to be saved to localStorage
* enableInputs(enable, divName)
  * Run when all inputs within a div need to be enabled/disabled
  * divName is the name of the div that the inputs need to change
  * if enable is true, inputs are enabled
  * if enable is false, inputs are disabled
* userLogout()
  * Run whenever anything with the ID "logout" is clicked
  * Logs the user out and removes saved localStorage items
  * Redirects to index
* getTodaysDate()
  * Returns the current date in "year-month-day" ex. 2017-07-11
* getLocalStorage()
  * Used in debugging to see what is saved in localStorage[]
* createSecondFB()
  * Used to create a second Firebase connection to the same app