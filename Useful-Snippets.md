# Useful Snippets

Get configuration value:
```php
Configuration::get_configuration_value ('FORM_NAME', 'FORM_VALUE');
```
Queue message and redirect. Status should be: success, warning or danger.
```php
CMS::Instance()->queue_message('Message','STATUS', Config::$uripath."/path/to/redirect");
```
Change page title dynamically from content controller:
```php
CMS::Instance()->page->title = $new_title;
```
Make column visible in back-end controller view - add "list" property to custom_fields.json file:
```json
{
	"title":"Client",
	"id":"client",
	"list":["dod"],
	"fields":[
```
Auto filter dropdown for custom field columns in back-end controller view - add "filter" property to custom_fields.json file:
```json
{
			"title":"Client",
			"id":"client",
			"list":["dod"],
			"filters":["dod"],
```