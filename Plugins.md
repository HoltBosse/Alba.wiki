A plugin consists of 2 files: **plugin_class.php** and **plugin_config.json**

# plugin_config.json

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

# plugin_class.php

The plugin_class.php file contains as class which must begin with "Plugin_" and the remainder of which must mirror the directory in which it is located.

The class must have 2 functions:

1. An init function which attaches the plugin to one or more hooks.
2. An execution function which is called by the actions/filters added in the init function.

## init

Inside your init function should be lines as follows

```php
CMS::add_action("content_ready_frontend",$this,'replace_year_placeholder'); // label, function, priority
```

* `"content_ready_frontend"`: the name of the hook you are subscribing to
* `$this`: reference to the current class
* `'replace_year_placeholder'`: the function in your plugin that will be handling this hook

## execution function

depending on your type of hook (see hooks page for more information), it will have two(action) or three(filter) params. 
filter hooks expect data to be returned back.

_Note: All $args passed to your plugin functions are passed as an array._

you should not use `...$args` in your function, else to access the params passed in you will have to do `$args[0][index_of_argument]`

## example

The plugin_class.php file for the core 'Auto Year' plugin is show below:

```php
<?php
defined('CMSPATH') or die; // prevent unauthorized access

class Plugin_core_autoyear extends Plugin {
    public function init() {
        CMS::add_action("content_ready_frontend",$this,'replace_year_placeholder'); // label, function, priority  
    }

    public function replace_year_placeholder($page_contents, ...$args) {
        // FILTER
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