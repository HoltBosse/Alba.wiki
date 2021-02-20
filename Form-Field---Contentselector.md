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