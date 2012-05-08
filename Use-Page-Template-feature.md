Actually in Wordless the Page Template WordPress feature is broken. This is because the WordPress templating system bypass the theme index.php page to get and render the templates, making Wordless unable to interact with them ( as seen in [#73](https://github.com/welaika/wordless/issues/73); look at comment [5574381](https://github.com/welaika/wordless/issues/73#issuecomment-5574381) to understand how them could be implemented in WordPress )

# Wordaround

**[@svenhanssen](https://github.com/svenhanssen)** have found a workaround to overcome this limit, making you able to use HAML and Wordless also in page templates:

Add a new file to your theme's root directory and a file `template-[name].php` and add the following code (e.g. companies index page).

```php
<?php
/*
    Template Name: Companies
*/

render_view("companies/index"); ?>
```