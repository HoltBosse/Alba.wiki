A plugin must be located in a sub-folder of the plugins folder.

A plugin consists of 2 files: **plugin_class.php** and **plugin_config.json**

The plugin_config.json file is used during plugin installation, and at run-time for version/author/description information. It is also the source for any form configuration fields that are required for the plugin (if any).

Show below is plugin-config.json file for the core 'Auto Year' plugin:

```json
{
	"title":"Auto Year",
	"location":"core_autoyear",
	"id":"auto_year_options",
    "description":"Replaces anything matching your string of choice in CMS front-end output with current year. Defaults to {YEAR}",
    "version":"1.0",
    "author":"Bob Mitchell",
    "website":"https://bobmitch.com",
	"fields":[
		{
			"name":"testoption",
			"id":"testoption",
			"type":"Text",
            "label":"Text to replace with year",
            "default":"{YEAR}",
            "required":false,
            "description":"If left empty, default value of {YEAR} will be used."
		}
	]
}
```

The plugin_class.php file contains as class which must begin with "Plugin_" and the remainder of which must mirror the directory in which it is located.

The class must have 2 functions:

1. An init function which attaches the plugin to one or more hooks.
2. An execution function which performs the plugin functionality - this function can be either and action or a filter, and must be either 'execute_action' or 'execute_filter' - the difference being that filter operates on and changes given data, and action performs in isolation.

The plugin_class.php file for the core 'Auto Year' plugin is show below:

```php
<?php
defined('CMSPATH') or die; // prevent unauthorized access

class Plugin_core_autoyear extends Plugin {
    public function init() {
        CMS::add_action("content_ready_frontend",$this); // label, function, priority  
    }

    public function execute_filter($page_contents, ...$args) {
        $override_year = $this->get_option('testoption');
        if ($override_year) {
            return str_replace($override_year, date("Y"), $page_contents);
        }
        else {
            return str_replace('{YEAR}', date("Y"), $page_contents);
        }
    }
}
```



