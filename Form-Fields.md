# Global Form Field Properties
				
### type
Denotes type. Possible values: 'text','rich','html','checkbox','image' [todo: complete]
### id
Unique id within form(s) displayed on the page
### name
Ostensibly used for simple fields as the parameter name passed in the submitted request and made available in PHP via the Input::getvar function.
### required
Boolean value true or false
### label
Displayed above input field when rendered
### default
Default value of field
### description
Displayed below input field to help give instructions to user
### save
True or False - assumed to be true by default. If set to false, allows the field to be used for presentational purposes without saving any data. e.g. Image previews, calculated values based on content id etc. In 'Content' controller admin view 'all' - each listed item's id is made available during rendering via: ```CMS::Instance()->listing_content_id```
### attribute_list
```json
"attribute_list":"hidden"
```
Common for text inputs that should be hidden from rendering.