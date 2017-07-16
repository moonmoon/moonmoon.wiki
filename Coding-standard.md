# Coding standards

Let's try to roughly follow the [PSR-2](http://www.php-fig.org/psr/psr-2/) standard 
without being over religious about it either :)

In particular:

## File format

* Save all files in UTF-8 encoding and make sure that no BOM is added if you are on Windows
* End lines should use Unix format (LF)
* For files that contain only PHP code, don't end them with `?>`

## Use of spaces

* Use 4 spaces for indenting, don't use tabs
* Don't leave trailing spaces at the end of your lines (most text editors allow removing them automatically when you save your file)

## Naming

* Variables and function/method names should use lowerCamelCase, ex: getThingsDone(), $myNiceVariable
* Unit tests are not concerned by this rule, the name of the methods being very verbose
* Classes names start with a capital Letter
* Use significant names if possible

## PHP version

* As of July 2017, we target PHP 5.6 and all the versions of PHP 7. Contributions to 
support older versions are welcome but support can't be offered.