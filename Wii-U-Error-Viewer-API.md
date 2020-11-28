`wiiuErrorViewer` is a global JavaScript object that exposes an API for showing error messages.

### Methods

#### `openByCodeAndMessage(errorCode, errorMessage)`

* **Arguments:**
     
    * `{int}` Error Code
    * `{String}` Message to Show User

* **Usage:**

    Shows any error code with a custom message to the user

#### `openByCode(errorCode)`

* **Arguments:**
     
    * `{int}` Error Code

* **Usage:**

    Shows system error message based on inputted code
