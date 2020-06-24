A Repeatable form field is a special field that allows another form to be used in a repeatable fashion.

The field can be used in the fields property of a form JSON file as shown below: Note that the form_path is relative to the root of the SimpleCMS installation.

```json
{
	"id":"testform",
	"fields":[
		{
			"name":"repeater",
			"id":"repeater",
			"type":"Repeatable",
			"label":"Testing Repeatable Form",
			"required":false,
			"form_path":"/testrepeatform.json",
			"description":"Testing repeatable form."
		}
	]
}
```

The repeated form is a regular form similar to this:

```json
{
	"id":"testrepeatform",
	"fields":[
		{
			"name":"txt1",
			"id":"txt1",
			"type":"Text",
			"label":"Txt Test 1",
			"required":true,
			"description":"Repeatable text fields 1."
		},
		{
			"name":"txt2",
			"id":"txt2",
			"type":"Text",
			"label":"Txt Test 2",
			"required":false,
			"description":"Repeatable text fields 2."
		}
	]
}
```

### Handling Repeatable Submissions

The fields will be submitted in arrays named after the field names in the repeatable form. The form handler will automatically handle this data server-side using the 'set_from_submit()' function call. eg.

```php
$test_form = new Form('/path/to/testform.json');
if ($test_form->is_submitted()) {
	$test_form->set_from_submit();
	if ($test_form->validate()) {
		$json = $test_form->serialize_json(); // all form data including repeater field
                $repeater = $test_form->get_field_by_name('repeater'); // get just repeater field
                $sub_forms = $repeater->forms; // access all repeater forms
                $first_repeater_form_json = $sub_forms[0]->serialize_json(); // get json for first form
        }
}
```

If the whole main form JSON is serialized, it will look similar to the following based on our example form above:

```json
[{
	"name": "repeater",
	"value": [{
		"name": "testrepeatform",
		"value": [{
			"name": "txt1",
			"value": "test 1"
		}, {
			"name": "txt2",
			"value": "test 2"
		}]
	}, {
		"name": "testrepeatform",
		"value": [{
			"name": "txt1",
			"value": "test 3"
		}, {
			"name": "txt2",
			"value": ""
		}]
	}]
}]
```