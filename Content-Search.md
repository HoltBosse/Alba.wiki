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



