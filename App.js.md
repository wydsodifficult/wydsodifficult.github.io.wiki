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
* getUserData()
  * Run when user data needs to be saved to localStorage
* logout()
  * Run whenever anything with the ID "logout" is clicked
  * Logs the user out and removes saved localStorage items
  * Redirects to index
* getTodaysDate()
  * Returns the current date in "year-month-day" ex. 2017-07-11
* getLocalStorage()
  * Used in debugging to see what is saved in localStorage[]
* createSecondFB()
  * Used to create a second Firebase connection to the same app