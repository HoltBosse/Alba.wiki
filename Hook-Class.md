Alba supports Hooks for plugins to be called at certain points in the rendering of pages to add plug in content or logic. a short list of current hooks is below (outdated):

* verify_user
* on_tag_save
* custom_content_search_select
* custom_content_search_form
* custom_content_search_where
* custom_content_search_params
* authenticate_user
* user_logged_in
* content_ready_admin
* content_ready_frontend
* before_content_save
* on_content_save
* on_category_save
* additional_login_options
* add_to_head
* logout_onclick_js
* validate_user_fields_form
* save_user_fields_form
* on_user_save
* display_user_fields_form
* render_custom_content_search_filters

action hooks are typically called as follows:

```php
Hook::execute_hook_actions('verify_user', $additional_params);
```

* `$additional_params`: is as many other arguments you want want to pass over to plugins subscribed to this hook


filter hooks are typically called as follows:

```php
Hook::execute_hook_filters('verify_user_filter', $data, $additional_params);
```

* `$data`: A single argument that is passed to plugins subscribed to the hook
* `$additional_params`: is as many other arguments you want want to pass over to plugins subscribed to this hook

See the [plugins page](https://github.com/holtbosse/alba/wiki/Plugins) for how to listen/subscribe to these hooks