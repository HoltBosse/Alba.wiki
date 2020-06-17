# Welcome to the SeamlessCMS wiki!
Why make yet another PHP/MySQL CMS? Because I wanted one that worked for me, that took the things I liked about Wordpress and Joomla (as well as some other systems) and put them together with some new things that streamline the way I work

The content part of the system is based around having a fixed set of fields which are necessary (such as title, state etc) stored in a single table, then having all the additional fields for other data points for custom content types be stored in another table - where these additional fields are driven by a simple JSON form description file that can be easily amended at any time. One of the most painful aspects of most CMS systems is having to keep your model up to date across both your code *and* your database. This system alleviates the need for that. Yes there are potential downsides if the custom fields are numerous, and the number of content items is vast, but these can be offset with caching or customizing the content class directly, but the ability to change your custom data simply by tweaking a JSON file is liberating.

The template part of the system is a little simpler than WP/Joomla, but with similar injection methods. A more flexible widget/module placement system allows per-page positioning, as well as per-page per-position options, and a simplified template overview to visualize per page what widgets are visible and where. 

Tagging is simplified compared to Joomla - there is no hierarchy, for example - but tags are global, and can individually be made available to, or hidden from use on any content type in the system.

The Page/Menu system is designed so that the Pages hierarchy is essentially the sitemap, where the URLs are controlled. The visible menu widgets can then be created in an independent hierarchy from the pages themselves - though a future planned feature will implement a second menu type which will be driven dynamically from a node point in the Pages  structure.
