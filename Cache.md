Simple caching mechanism now in place. For now only used for full-page caching, but helps tremendously on pages where DB calls are a little sluggish but don't have to be immediately up-to-date. (Looking at you Starks).

Speaking of Starks - as well as being the reason I worked on this - they were used for testing too - see https://starks.holtbosselabs.com

***

Caching is only used if the $caching variable is present in _config.php_

```php
static $caching = [
    "type" => "fullpage",
    "time" => 15,
    "ignore" => ["/contact-us"]
];
```

"type" isn't used yet - but future work will enable either module-only caching, controller-only or a combination. This would enable smaller cache files/storage, and per-entity cache times etc.

"time" - time in minutes max cache time. 

"ignore" - array of URI partial matches to be ignore by caching system. currently checks for string being at START of URL, so a whole blog can be uncached if ignore array entry just has "/blog".  

***

Pages where dynamic values are **required**, such as recaptcha fields, API endpoints etc  should _never_ be cached or they won't work as expected, or at all.

Cached files are stored in webroot/cache, and are named with a type prefix and a hashed version of whatever unique resource identifier was used to generate them.

e.g. 
/cache/url_3ecf5d9f4e82b22c5dc5c95e2de39018

***

A note is injected for URL caches before either page is generated or served from cache noting cache status.

Ignored cache hits:

![image](https://user-images.githubusercontent.com/23583515/189484438-4ddffe61-d153-4b3c-91cc-417ac0c4519d.png)

Served cache hits:

![image](https://user-images.githubusercontent.com/23583515/189484467-4e923fb3-43ea-4577-a98f-8598d1fbf899.png)