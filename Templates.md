A template requires a minimum of 3 files, and the folder must be located in /templates.

The three files are:

## positions.json

A simple JSON file that contains an object with a property called 'positions'. eg.

```json
{"positions":[
	"Top Nav",
	"Header",
	"Above Content",
	"Under Content",
	"After Content",
	"Sidebar",
	"Footer"
]}
```

These positions are used for widget placement control and should not be altered once content creation has started, though new positions can be added at any time.

## layout.php

A stand-alone PHP file that contains an extremely cut-down version of your template, and is used to help content-creators visualize the location and ordering of widgets and content within your site for a given page.

Aside from HTML and CSS, the file should contain firstly variables to track both the page being edited as well as the available positions:

```php
$edit_page_id = CMS::Instance()->edit_page_id;
$template->positions = JSON::load_obj_from_file(__DIR__ . '/positions.json');
```

And secondly, within each area of your simplified layout.php template, render the widget information in each location:

```php
<?php $template->output_widget_admin('POSITION NAME', $edit_page_id);?>
```

