## Application-level attributes

* **Mailgun Public API Key**

    Enter your Mailgun Public API key (Note: this is NOT your private key!)

* **Timeout**

    Time to wait for server response before giving up, in milliseconds. Default is 30,000 ms (30 seconds).

* **Message: invalid email address**

    Message to show when the email address is evaluated to be invalid.

* **Message: too long**

    Message to show if the email address is too long (maximum length is 512 characters).

* **Message: must have @**

    Message to show if email address doesn't include the @ symbol.

* **Message: too many @**

    Message to show if the email address has more than one @ symbol.

## Page-level attributes

* **Show Validation Result**

    Leave default to Yes to have the item show a success/fail result next to the item.
    Set to No if you want to use dynamic actions to run your own custom code.