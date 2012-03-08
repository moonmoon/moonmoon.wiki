Contributions are welcome. However keep in mind that moonmoon tries to be smart and simple.

(This Documentation is a Work In Progress)

## Coding standards
Let's try to roughly follow the PEAR standard without being over religious about it either :)
[Pear Coding Standards](http://pear.php.net/manual/en/coding-standards.php)

In particular:

### File format
* Save all files in UTF-8 encoding and make sure that no BOM is added if you are on Windows
* End lines shouls use Unix format (LF)
* For files that contain only PHP code, don't end them with ?>

### Use of spaces
* use 4 spaces for indenting, don't use tabs
* don't leave trailing spaces at the end of your lines (most text editors allow removing them automatically when you save your file)

### Naming
* variables and function/method names should use lowerCamelCase, ex: getThingsDone(), $myNiceVariable
* Classes names start with a capital Letter
* use significant names if possible

### PHP version
* Currently, as of March 2012, we are targetting PHP 5.2 because many Hosting companies are still behind.
 We'll keep an eye on the evolution of the market and will bump this requirement up as soon as we can.