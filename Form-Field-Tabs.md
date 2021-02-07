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

