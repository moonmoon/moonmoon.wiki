# FAQ - Frequently Asked Questions

## Moonmoon has stopped updating/loading feeds
* Try to clear the /cache folder
* open cron.php in your browser and check if there are any errors

## Common PHP error messages

- `Deprecated: Assigning the return value of new by reference is deprecated in app/lib/simplepie/simplepie.inc on line 716`

This error may be shown if you are using PHP >= 5.3. The Simple Pie library included in the v8.12 of moonmoon is old. In the times when this library was written, PHP was not passing all the objects/instances by reference, so you had to specify it "by hand". [The suggested fix is to replace all the occurrences of `=&` by `=` in the `simplepie.inc` file](https://github.com/mauricesvay/moonmoon/issues/78#issuecomment-225552461).

- `Strict Standards: Non-static method Spyc::YAMLLoad() should not be called statically in admin/index.php on line 8`

This error may be shown if you are using PHP >= 5.3. The Spyc library is not declaring `Spyc::YAMLLoad()` as a static function but using the `::` syntax to call it, which is against PHP's standards. [The suggested fix is to dismiss the display of those errors by using `error_reporting(E_ALL & ~E_STRICT);` in `index.php` and `admin/index.php`](https://github.com/mauricesvay/moonmoon/issues/78#issuecomment-225556539).