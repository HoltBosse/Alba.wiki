The Configuration class provides a simplified method of storing and retrieving form data in SeamlessCMS without requiring a custom controller/model usually required when using the [Form](https://github.com/bobmitch/SeamlessCMS/wiki/Form-Class) class directly.

## Retrieving A Configuration Value
Looks for the form name in the Configurations table, and retrieves the JSON encoded value stored for the matching field. _If values do not exist, or form has not previously been saved to database, the default values used in your form JSON will be used_.

Note: JSON form files must be stored in _/admin/forms_

```php
$debug_value = Configuration::get_configuration_value ('general_options', 'debug');
```
## Handling A Configuration Form
Create Form object and load configuration form JSON.
```php
$general_options_form = new Form(CMSPATH . "/admin/forms/general_options.json");
```
Create the configuration object based on this form.
```php
$general_options_config = new Configuration($general_options_form); 
```
Load existing values for configuration form from database. _If values do not exist, or form has not previously been saved to database, the default values used in your form JSON will be used_.
```php
$general_options_config->load_from_db();
```
Save submitted values to the database
```php
$submitted = CMS::Instance()->getvar('form_general_options');
if ($submitted) {
	// update form with submitted values
	$general_options_form->set_from_submit();
	// create new config object based on updated form and save
	$general_options_config = new Configuration($general_options_form); 
	
	$saved = $general_options_config->save();
	if ($saved) {
		CMS::Instance()->queue_message('Options saved','success',Config::$uripath."/admin/settings/general");
	}
	else {
		CMS::Instance()->queue_message('Error saving general options','danger',Config::$uripath."/admin/settings/general");
	}
}
```
Display the configuration form in a view - generally this should be inside a form element with appropriate action.
```php
$general_options_form->display_front_end();
```
