## Send email

Follow these steps to implement a simple form to send emails to website owner.

## Installation

### Page structure

Find it here: https://github.com/lucacrippa88/build-modular-webapp/blob/master/sendemailpage.php

Be sure to use the right conventions for form names and ids.

### Recaptcha protection

First, you will have to add before the `<body>` tag of the webpage the following script:

`<script src='https://www.google.com/recaptcha/api.js'></script>`

This will enable the Recaptcha protection. Then, go to the website of Recaptcha: https://www.google.com/recaptcha/

Register and add your domain. You will have a sekret key and a public key.

Put the secret key in the `SendEmail.php` file.
Put the public key in the send email webpage, into the form at `data-sitekey=""`.

### PHP API

Use the PHP code listed here: https://github.com/lucacrippa88/build-modular-webapp/blob/master/api/SendEmail.php