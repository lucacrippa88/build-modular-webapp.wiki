## Installation

Copy the code listed in this [repo](https://github.com/lucacrippa88/build-modular-webapp/tree/master/login) in the root folder of your website.

## Protect pages

Include in the head of each page to be protected the following:

`<script type="text/javascript" src="login/login.js"></script>` 

Then add the function:

`<script>protectPage();</script>`

Now your page is protected! Each unlogged user will be redirected to login page.