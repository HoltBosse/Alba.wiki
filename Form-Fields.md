# 

# Global Properties
All form fields regardless of type should have the following properties available.
### type
Denotes type. Possible values: 'text','rich','html','checkbox','image' [todo: complete]
### id
Unique id within form(s) displayed on the page
### name
Ostensibly used for simple fields as the parameter name passed in the submitted request and made available in PHP via the Input::getvar function.
### required
Boolean value true or false
### label
Displayed above input field when rendered
### default
Default value of field
### description
Displayed below input field to help give instructions to user
### save
True or False - assumed to be true by default. If set to false, allows the field to be used for presentational purposes without saving any data. e.g. Image previews, calculated values based on content id etc. In 'Content' controller admin view 'all' - each listed item's id is made available during rendering via: ```CMS::Instance()->listing_content_id```
### attribute_list
```json
"attribute_list":"hidden"
```
Common for text inputs that should be hidden from rendering.

### logic

Visibility of fields can be dictated by values of other form fields on the page. Using the following logic property in the field's JSON:

```json
"logic":[
	[
		{
			"field": "logic1",
			"test": "==",
			"value": "pdf"
		}
	]
]
```
The logic field itself is and array of arrays, where each 'top level' array is an 'or'. Each inner array is an array of 'ands'.

# Unique Form Field Examples

## Contentselector

```json
{
    "type":"Contentselector",
    "id":"placeofdeath",
    "name":"placeofdeath",
    "required":false,
    "label":"Place Of Death",
    "content_type":"location",
    "default":"0",
    "empty_string":"None",
    "tags":["place-of-death","anothertagalias"]
}
```

Example of content selector setup. Allows dropdown choice of a content item of specific content_type (given as id or alias or content type).
Empty string denotes the option displayed text for a zero value element in the option list when the field is not required.
Tags denotes a list of tags that must be present on any content item to be shown in the list.

## HTML
```json
{
    "type":"HTML",
    "save":false,
    "html":"<div class='custom-class' id='custom-id'><h1>Custom Heading</h1><p>Write some custom text/markup to be rendered in this form.</p></div>"
}
```

## Image
```json
{
    "name":"primaryimage",
    "id":"primaryimage",
    "type":"Image",
    "label":"Image",
    "required":false,
    "default":0
}
```

## Text

### input_type
Optional, will default to text. Alternative values:

#### date
Will show a calendar input.

```json
{
    "label":"Start",
    "name":"start",
    "id":"start",
    "type":"Text",
    "required":false,
    "filter":"STRING",
}
```

## Antispam
A field that can target a specified _non-repeatable_ field to check for certain characteristics to determine validity for anti-spam purposes

### Additional Arguments

### fieldname (required)
The 'name' of the field that this anti-spam field should be checking. To check multiple fields, use multiple instances of this Antispam field.

### blacklist_location (optional - defaults to /blacklist.txt - required if use_blacklist is set to true)
Path of a text file relative to CMS root containing list of blacklisted words.

### use_blacklist (optional - defaults to false)
Boolean to indicate use of blacklist

### block_urls (optional - defaults to false)
Boolean to indicate checking target field for URL

### charset_check (optional - defaults to false)
Boolean to indicate checking for cyrillic characters

### fake_thanks_url (optional)
If passed will redirect to a fake success page that may help bots believe that they were successful.

#### Example
```
{
	"name":"antispam",
	"type":"Antispam",
	"use_blacklist":true,
	"charset_check":true,
	"block_urls":true,
	"blacklist_location":"/admin/controllers/home/views/default/blacklist.txt",
	"fieldname":"testfield"
}
```
***

## File Uploader
A form field designed to support the uploading of files. Performs client-side and server-side validation of those files on submit.

### Additional Arguments
#### max_size
Maximum size in bytes allowed for individual files. Note that php.ini upload_max_filesize will override if it is smaller. May have issues when all files together exceed size of php.ini post_max_size.

#### mime_type
Accepts only a .json array of strings representing allowed file/mime types for client-side and server-side validation. File extensions are _not_ supported. See [common mime types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types).

#### Example

```
{
        "type":"FileUploader",
        "label":"Resume",
        "name":"resume",
        "id":"resume",
        "max_size":2000000,
        "mime_type": [
            "application/msword",
            "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
            "application/pdf",
            "image/jpg",
            "image/png",
            "text/plain"
        ],
        "multiple":false,
        "required":false
}
```

### BONUS: Processing Files After Upload
File field class does no file handling automatically. The php function below is somewhere to start, however.

##### File Handling Example
```
// Moves files uploaded from a form input with name="$input_name" to $move_to directory.
// Returns: An object with properties of:
//      $success = true/false, based on successful move of all files and
//      $files = [], an array containing complete filepath of each file successfully moved.
function moveUploadedFilesTo($input_name, $move_to) {

    $num_files = count($_FILES[$input_name]['name']);
    $success_log = [];
    $files = [];
    for ($i = 0; $i < $num_files; $i++) {

        $file_name = basename($_FILES[$input_name]['name'][$i]);
        $new_filepath = $move_to . "/" . $file_name;

        $success = move_uploaded_file($_FILES[$input_name]['tmp_name'][$i], $new_filepath);
        array_push($success_log, $success);
        if($success) {
            array_push($files, $new_filepath);
        }
    }
    $return_object = new stdClass();
    $return_object->success = !in_array(false, $success_log);
    $return_object->files = $files;
    return $return_object;
}
```

## Select

### Additional Field Properties

#### select_options
Defines the text/value pairs to be shown in the dropdown - see example below

Note - make sure and set the "filter" property to something that will handle the values set in the select_options (e.g. STRING filter for string values)

```json
{
    "type":"Select",
    "id":"orderby",
    "name":"orderby",
    "required":true, 
    "label":"Order By",
    "default":"id",
    "description":"Set teaser ordering option.",
    "filter":"STRING",
    "placeholder":"Please select",
    "select_options":[
        {"text":"ID","value":"id"},
        {"text":"Ordering","value":"order"},
        {"text":"Created Date","value":"created"}
    ]
}
```

Note that placeholder is used if the field is set to be required - an empty value option is inserted as the first child of the rendered select element which must be changed to a valid value in order to be submitted.

## Tabs

Forms containing tabbed areas can be created by using the following json in a form json file:

```json
{
	"type":"Tab",
	"mode":"tabs",
	"id":"tabidgoeshere",
	"tabs":["Tab Heading 1","Tab Heading 2","Tab Heading 3"]
},
{
	"type":"Tab",
	"mode":"tabscontentstart"
}
```

Then each piece of tabbed content is created as follows:

```json
{
	"type":"Tab",
	"mode":"tabstart"
}

Other form fields go here to create tab content


{
	"type":"Tab",
	"mode":"tabend"
}
```

Finally close off the tabbed area by adding the following:

```json
{
	"type":"Tab",
	"mode":"tabscontentend"
}
```