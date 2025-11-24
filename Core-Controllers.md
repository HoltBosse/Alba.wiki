Core controllers are controllers which take priority over any controller called by a page in the system.

For example, Alba ships with a core controller called "image", and whenever the first segment of a URL matches the word "image", the image core controller is called.

The controller name must match both the name of the custom controller folder as well as the first segment of the URL.

They are useful, for example, if you need to provide a JSON REST API - your controller can return the data based on the query, making use of any CMS functions, and execution is terminated before the CMS loads any template.