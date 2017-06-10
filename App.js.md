## On Document Ready
* hideNav() is run from operations-navbar.html or employees-navbar.html to hide the unused sidenavbar
* initFirebase()

***
## Functions
* localStorageCheck()
  * Returns true if HTML5 Local Storage is supported
  * Returns false otherwise
* initFirebase()
  * Initializes firebase using the appropriate keys
* passCheck()
  * Changes elements based on whether or not passwords match up
  * Used in [Register.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Register.html)
* passMinCheck()
  * Changes elements based on whether or not password is at least 8 characters long
  * Used in [Register.html](https://github.com/wydsodifficult/wydsodifficult.github.io/wiki/Register.html)
* createCompany()
  * Run when creating a company initially
* progressBar(progressDiv, incrementVal)
  * progressDiv is the id of the progress-bar div
  * incrementVal is the percent value of how much the progress-bar should increase
  * Changes the values of a progress-bar when called