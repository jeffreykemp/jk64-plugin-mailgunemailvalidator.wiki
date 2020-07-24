* **validationInProgress**

    Fires when the validator is running (awaiting a response from Mailgun). No attributes.

* **validationCompleted**

    Fires when the validator returns a result. In older versions of the pluging this was called `validationSuccess`.

    * `this.data.is_valid` = true if the email address appears to be valid; false otherwise
    * `this.data.did_you_mean` = a suggested corrected email address (may be provided whether is_valid is true or false) - note that there is no guarantee this will necessarily be a valid email address, however.
    * `this.data.parts.domain` = domain part of the email address, e.g. "example.com"
    * `this.data.parts.local_part` = mailbox name of the email address, e.g. "joe.bloggs"

* **validationError**

   Fires when the validator returns an error. The error might be due to the email not being in the right format (e.g. missing an `@`) or a system error (e.g. a timeout awaiting response from the server).

   `this.data.errorMessage` - the error message from the validator