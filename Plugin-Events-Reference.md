* **validationInProgress**

    Fires when the validator is running (awaiting a response from Mailgun). No attributes.

* **validationSuccess**

    Fires when the validator returns a "successful" result.

    `this.data.data` - a JSON object (refer to [Sample JSON](https://github.com/mailgun/validator-demo) here) including the following attributes

       * `this.data.data['is_valid']` = true if the email address appears to be valid; false otherwise
       * `this.data.data['did_you_mean']` = a suggested corrected email address (may be provided whether is_valid is true or false) - note that there is no guarantee this will necessarily be a valid email address, however.

* **validationError**

   Fires when the validator returns an error. The error might be due to the email not being in the right format (e.g. missing an @ symbole) or a system error (e.g. a timeout awaiting response from the server).

   `this.data.errorMessage` - the error message from the validator