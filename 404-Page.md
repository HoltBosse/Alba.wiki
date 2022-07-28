# Adding a 404 Page
Alba has inbuilt capabilities to redirect user's requests for non-existent URLs to a dedicated 404 page.

## 404 Creation
To create a custom 404 page create a `my_404.php` file in the root directory of your web server. The core will automatically begin redirecting nonsense requests to that 404 page. Like any other php file you can write custom content to deliver as unique or boring a 404 page as you want. It is strongly recommended to begin with the first two lines of the following block of code to maintain Alba's security.

```
<?php
defined('CMSPATH') or die; // prevent unauthorized access

echo "<p>Your PHP here. I.E. " . date("l") . " is just not your day.</p>";
?>
<p>Your HTML here. I.E. Is there a cat on your keyboard?</p>
```

## How to Redirect Elsewhere (i.e. How to Bypass Alba/Bob's Design)
If you want to build a 404 page that lives inside of the rest of the CMS without changing the core (for instance to utilize a dedicated controller or custom template) you can repurpose `my_404.php` to redirect to a desired page. See the following code for an example of `my_404.php` that redirects nonsense URL requests to another address.

```
<?php
defined('CMSPATH') or die; // prevent unauthorized access

$redirect_url = "https://www.google.com";      // redirects to google
$another_redirect_url = "/";                   // redirects to home page
$redirect_header = "Location: " . $redirect_url;
header($redirect_header);
die();  // important for security
```