It's now possible to define custom fields for categories and tags.

## Tags

Tags are simple. Create a valid .json form file in the CMS root and call it:

```
tag_fields.json
```

## Categories

Categories are defined on a per-content-type basis. Create a valid .json form file and put it inside the root of the appropriate controller:

```
/controllers/CONTROLLER/cat_fields.json
```

The data from these forms is serialized via the Form class serialize function and is stored as a JSON key->value object string in the tags/categories table field called 'custom_fields'.