# Additional Field Properties

## select_options
Defines the text/value pairs to be shown in the dropdown - see example below

Note - make sure and set the "filter" property to something that will handle the values set in the select_options (e.g. STRING filter for string values)

## Example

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