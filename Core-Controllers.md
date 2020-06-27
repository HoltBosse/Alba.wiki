Core controllers are controllers which take priority over any controller called by a page in the system.

For example, SeamlessCMS ships with a core controller called "image", and whenever the first segment of a URL matches the word "image", the image core controller is called.

Custom core controllers can be added to the system by added an array containing the controller folder name(s) in the main config.php file. e.g.

```php
static $user_core_controllers = ["myapicontroller"];
```

The controller name must match both the name of the custom controller folder as well as the first segment of the URL. Custom core controller folders must be located inside the core/controllers folder.

They are useful, for example, if you need to provide a JSON REST API - your controller can return the data based on the query, making use of any CMS functions, and execution is terminated before the CMS loads any template.