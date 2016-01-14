You're more than welcome to utilize the core WordPress template hierarchy or build your templates in whatever way you wish.  As theme developers, I fully expect many of you will want to do so.  For that reason, I've largely left templating to you.

However, there is a basic template hierarchy that you can use if you wish to do so:

## The hierarchy

**Single Theme:**

* `$template.php`
* `theme-single.php`
* `theme-designer.php`

*The template can be overwritten with a custom field of `template` with the file name as the value (path of theme folder), which works just like page templates.  There's no UI for this feature built in though.  It's hidden just in case someone wants to use it.*

**Theme Archive:**

* `theme-archive.php`
* `theme-designer.php`

**Author Archive:**

* `theme-author.php`
* `theme-archive.php`
* `theme-designer.php`

**Subject Archive:**

* `theme-subject.php`
* `theme-author.php`
* `theme-designer.php`

**Feature Archive:**

* `theme-feature.php`
* `theme-archive.php`
* `theme-designer.php`
