Retrieving multiple content items, searching, pagination, and filtering are all done with the Content_Search class.

This class is used internally on the admin side for all content retrieval functionality. Here is how it is used in the content view area:

```php
$content_search = new Content_Search();

$content_search->searchtext = $search;
$content_search->type_filter = $content_type_filter;
$content_search->page = $cur_page;
if ($order_by) {
	$content_search->order_by = "ordering";
	$content_search->order_direction = "ASC";
	$content_search->page_size = 99999999; // silly large number
	$content_search->page = 1; // always one for ordering view
}

$all_content = $content_search->exec();
$content_count = $content_search->get_count();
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
$content_search = new Content_Search();
$content_search->type_filter = 2;
$content_search->published_only = true;
$content_search->list_fields = ['brand'];
$content_search->page = $cur_page;
$content_search->filters = array('f_brand'=>'2');  // note custom fields require f_ prefix in filters
$all_content = $content_search->exec();
$content_count = $content_search->get_count();
```

Multiple filters can be set in the filters array:

```php
$content_search->filters = array('f_brand'=>'2', 'category'=>3); 
```

Note: Each filter added will be _additive_ in nature. More complex boolean logic will require a manually created query. 