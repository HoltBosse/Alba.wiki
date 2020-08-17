A plugin must be located in a sub-folder of the plugins folder.

A plugin consists of 2 files:

plugin_class.php and plugin_config.json

The plugin_config.json file is used during plugin installation, and at run-time for version/author/description information. It is also the source for any configuration fields that are required for the plugin (if any).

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



