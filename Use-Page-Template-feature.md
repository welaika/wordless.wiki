Currently in Wordless the [Page Templates](http://codex.wordpress.org/Pages#Page_Templates) WordPress feature is broken. This is because the WordPress templating system bypasses the theme's `index.php`, which Wordless normally uses to route to the correct view (as seen in [#73](https://github.com/welaika/wordless/issues/73); look at comment [5574381](https://github.com/welaika/wordless/issues/73#issuecomment-5574381) to understand why a tighter integration with WordPress is not currently possible).

# Workaround

**[@svenhanssen](https://github.com/svenhanssen)** has come up with a workaround to overcome this limit, making it possible to use HAML and other Wordless goodness in page templates.

Just create a `template-[name].php` at the root of your theme as you normally would, and use the following code:

```php
<?php
/*
    Template Name: Companies
*/

render_view("companies/index"); ?>
```