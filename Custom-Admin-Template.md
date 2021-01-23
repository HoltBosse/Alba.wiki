A custom admin template can be created/used by specifying a new configuration option in 'config.php' called $admintemplate. 

e.g.

```
static $admintemplate = 'testadmintemplate';
```

It's best to create this based on a copy of the existing 'clean' admin template and expand/change styling from there, but entirely possible to completely replace the back-end of the site, as long as there is an 'index.php' file in the folder specified by the admintemplate variable.