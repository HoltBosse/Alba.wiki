Create, submit, validate and display simple forms based on a JSON structure. Responsibility for saving/loading permanent data rests with your own controller/code, or you may use the [Configuration](https://github.com/bobmitch/SeamlessCMS/wiki/Configuration-Class) class to easily save/load single form data to the configuration table.

[Beta Form Builder](https://dev.holtbosselabs.com/formbuilder)

## Form JSON
Every form is a JSON file with the following two properties: 
* A string called "id". "id" is used for both rendering the form as well as checking server-side submission and validation. It has to be unique, at least on the page it is being rendered.
* An array of field objects called "fields". 
```json
{
	"id":"testform",
        "list":["test_text_field"],
	"fields":[
		{
			"name":"test_text_field",
			"id":"test_text_field",
			"type":"Text",
			"label":"Test Text Field",
			"required":true,
			"description":"An example description",
			"maxlength":255,
			"minlength":3,
			"filter":"STRING"
		},
		{
			"name": "test_text_field2",
			"id": "test_text_field2",
			"type": "Rich",
			"label": "Test Text Field 2",
			"required": true,
			"description": "HTML Field",
			"filter": "RAW"
		}
	]
}
```
## Form Fields
Every field is a sub-class of the Field class in "/core/field.php". A field is an auto-loaded class based on the type in the form JSON. For example, type "Text" will attempt to auto-load the class "Field_Text" in the file "/core/fields/Field_Text.php". 

New custom fields can easily be created by duplicating an existing class file in "/core/fields" and changing the filename and class definition in the new file.

All fields can use the 'wrapclass' property to add a given class string to the wrapper of the field. This can be useful when showing forms on the front end where values are pre-populated client-side but still required.

The following field types ship with the default SeamlessCMS installation: [**TODO - link to pages**]
* Text
* Textarea
* TagSingle
* TagMultiple
* Select
* Rich
* Positionselect
* ContentTypeselector
* Contentselector
* ContentPicker
* Checkbox
* Allcontentselector
* Tree
* Pageselector
* Image
* [Repeatable](https://github.com/bobmitch/SeamlessCMS/wiki/Form-Class---Repeatable)

## Using A Form
First, create a form object passing the path to the JSON form. If the file is not found, an error will be shown, and the resulting object will have an empty _fields _property.
```php
$myform = new Form(CMSPATH . "/path/to/form/myform.json");
```
Display the form. Generally this should be inside a form element with appropriate action. The **display_front_end** function will _not_ render a form element, as forms are typically built up with multiple form objects.
```php
$myform->display_front_end();
```
Handle form submission:
```php
$submitted = $myform->is_submitted();
if ($submitted) {
	// update form with submitted values
	$myform->set_from_submit();
        // check validation
	if ($myform->validate()) {
		// do something with form data
	}
	else {
		// handle invalid form
	}
}
```

To get a particular field value:
```php
$title = $new_content_type_form->get_field_by_name('title')->default;
```
