Images uploaded to the system are forced to have an alt+title by default for accessibility purposes.

Once an image id has been obtained (via an image field or other API), the image can be rendered in the following way:

First, create an image class object with the id of the image as the parameter:

```php
$img = new Image(3); 
```

This contains properties such as filename, dimensions and title/alt tags.

A standard image element can be rendered easily with these tags using the following method:

```php
$img->render('thumb','foo', true, ['fmt'=>'webp','loading'=>'eager']); 
```

The first passed parameter indicates the size of the image. At the time of writing 3 sizes are available:

* original - whatever size the image was uploaded at
* web - max width of 1920px, reduced at generation time if required
* thumb - a 250px wide version of the file created dynamically as required

- or a number representing the px width of the image.

The second parameter is the text of class attribute to be rendered in the markup for the image.

The third parameter is a boolean indicating if the image markup should be output immediately [true], or simply returned to the caller [false]. 

The fourth (optional) parameter is an array with the following possible keys:

* fmt = the format ('webp','jpg','png')
* q = quality (e.g. 75) - default is 70
* w = width (will supersede the size url segment if it is given) - default is 'web'
* loading = should be either 'lazy' or 'eager' depending on use-case - default is lazy

## In One Line

If you want a one-liner for image rendering you can use parenthesis like so:

```php
$img = (new Image($image_id))->render();
```