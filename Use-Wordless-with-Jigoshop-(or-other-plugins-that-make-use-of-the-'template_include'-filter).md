##Issue
As per [Issue 170 ](https://github.com/welaika/wordless/issues/170), the [Jigoshop](https://github.com/jigoshop/jigoshop) ecommerce plugin for wordpress does not work out of the box with Wordless. This is due to Jigoshop's use of the `template_include` filters in [jigoshop_templates.php](https://github.com/jigoshop/jigoshop/blob/dev/jigoshop_templates.php#L82).

##Solution
Based on [this](https://github.com/welaika/wordless/issues/170#issuecomment-30430720) suggestion and some other learnings, the following method will allow Wordless users to integrate Jigoshop templates into the Wordless structure.

1. add in `config/initializers/hooks.php` (or other initializer php)
```
remove_filter( 'template_include', 'jigoshop_template_loader' );
```

2. Copy the `plugins/jigoshop/templates` (as per jigoshop [documentation](http://forum.jigoshop.com/kb/customize-jigoshop/theming-with-jigoshop)) into a new `jigoshop` folder in the `theme/views/` folder.

3. Create relevant conditionals in the wordless router `index.php`:
```
    if ( is_post_type_archive('product') ||  is_page( jigoshop_get_page_id('shop') )) {
        render_view('jigoshop/archive-product');
    }
```

4. Remove `get_header('shop');` and `get_footer('shop');` from the templates in `theme/views/jigoshop` (the header and footer are already called in `default.html.haml` by Wordless)

5. Jig away!