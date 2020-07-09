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

A stand-alone PHP file that contains an extremely cut-down version of your template, and is used to help content-creators visualize and manage the location and ordering of widgets and content within your site for a given page.

Aside from HTML and CSS, the file should firstly contain variables to track both the page being edited as well as the available positions:

```php
$edit_page_id = CMS::Instance()->edit_page_id;
$template->positions = JSON::load_obj_from_file(__DIR__ . '/positions.json');
```

And secondly, within each area of your simplified layout.php template HTML markup, render the widget placement/management tool:

```php
<?php $template->output_widget_admin('POSITION NAME', $edit_page_id);?>
```

## index.php

The main template file - a standard PHP/HTML file.

To render additional CMS HEAD element content - such as OpenGraph data, page title, analytics code - use this _inside_ your templates HEAD element. The output of head rendering function can be influenced by content controllers such as blog views to change OG/title information.

```html
<!--CMSHEAD-->
```

To render the widgets for a given position on the current page:

```php
<?php CMS::Instance()->render_widgets('POSITION NAME');?>
```

To render the main content for the current page:

```php
<?php CMS::Instance()->render_controller(); ?>
```

