# Configuration Class

Easily create custom forms to store information that can be accessed anywhere in your code. 

## Create New Configuration Form

```php
$general_options_form = new Form(CMSPATH . "/admin/forms/general_options.json");
```
This creates a SeamlessCMS form (TODO: link to form page) based on your form JSON.

```php
$general_options_config = new Configuration($general_options_form); 
```
Creates the configuration object based on this form.

```php
$general_options_config->load_from_db();
```
Load existing values for configuration form from database. _If values do not exist, or form has not previously been saved to database, the default values used in your form JSON will be used_.