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