Easily create custom forms to store information that can be accessed anywhere in your code. 

## Handling A Configuration Form

First load your [form](https://github.com/bobmitch/SeamlessCMS/wiki/Form-Class) JSON.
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
