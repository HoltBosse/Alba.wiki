# Additional Field Properties

## select_options
Defines the text/value pairs to be shown in the dropdown - see example below

## Example

```
{
	"type":"Select",
	"id":"orderby",
	"name":"orderby",
	"required":true, 
	"label":"Order By",
	"default":"id",
	"description":"Set teaser ordering option.",
	"select_options":[
		{"text":"ID","value":"id"},
		{"text":"Ordering","value":"order"},
		{"text":"Created Date","value":"created"}
	]
}
```

