Retrieving multiple content items, searching, pagination, and filtering are all done with the ContentSearch class.

This class is used internally on the admin side for all content retrieval functionality. Here is how it is used in the content view area:

```php
$ContentSearch = new ContentSearch();

$ContentSearch->searchtext = $search;
$ContentSearch->type_filter = $content_type_filter;
$ContentSearch->page = $cur_page;
if ($order_by) {
	$ContentSearch->order_by = "ordering";
	$ContentSearch->order_direction = "ASC";
	$ContentSearch->page_size = 99999999; // silly large number
	$ContentSearch->page = 1; // always one for ordering view
}

$all_content = $ContentSearch->exec();
$content_count = $ContentSearch->get_count();
```

Publicly accessible properties can be set before the exec() function is called:

```php
public $order_by;
public $order_direction;
public $type_filter;
public $published_only;
public $list_fields;
public $ignore_fields;
public $page;
public $searchtext;
public $page_size;
public $filters; // array of tuples where 0=colname and 1=value to match e.g. [['note','test']]
```

Once all parameters are set (or defaults are used), call the `exec()` function of the object. This will return an array of objects, or false if nothing found.

The total count of all content items possibly found by the exec function **BEFORE PAGINATION** can be retrieved using the `get_count()` function. This is useful for showing pagination controls or totals for end-user information.

**If no list_fields are set, then _all_ saveable fields in the custom_fields.json 'list_fields' property are retrieved** (ignore_fields is still honored).

***

### <a name="ex">Search by custom fields example</a>

```php
$ContentSearch = new ContentSearch();
$ContentSearch->type_filter = 2;
$ContentSearch->published_only = true;
$ContentSearch->list_fields = ['brand'];
$ContentSearch->page = $cur_page;
$ContentSearch->filters = ['brand'=>'2'];
$all_content = $ContentSearch->exec();
$content_count = $ContentSearch->get_count();
```

Multiple filters can be set in the filters array:

```php
$ContentSearch->filters = ['brand'=>'2', 'category'=>3]; 
```

Note: Each filter added will be _additive_ in nature. More complex boolean logic will require a manually created query. 