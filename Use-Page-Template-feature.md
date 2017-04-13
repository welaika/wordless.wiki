Make a folder in theme's root named `page-templates` and create a consistently named php file

```bash
mkdir page-templates
touch page-templates/static.php
```

and write it as follow

```php
<?php
/*
* Template Name: Static
*/

include(get_template_directory() . '/index.php');
```

Write down an ad-hoc template, e.g. `theme/views/layout/static.html.pug`

```pug
doctype html
html
  head= render_partial("layouts/head")
  body
    .page-wrapper
      header.site-header This is my static page template
      section.site-content= wl_yield()
      footer.site-footer= render_partial("layouts/footer")
    // jQuery and application.js is loaded by default with wp_footer() function. See config/initializers/default_hooks.php for details
    - wp_footer()
```

then in your router you can control as you wish

```php
/* ./index.php */
<?php

/*
 * Making sure Wordless plugin is enabled
 */

if (!class_exists("Wordless")) {
  echo "This theme requires the <a href='https://github.com/welaika/wordless'>Wordless plugin</a> in order to work. Please, install it now!";
  die();
}

/*
 * In this page, you need to setup Wordless routing: you first
 * determine the type of the page using WordPress conditional tags,
 * and then delegate the rendering to some particular view using
 * the `render_view()` helper.
 *
 * To specify a layout other than the default one, please pass it as
 * the second parameter to the `render_view()` method.
 *
 * For a list of conditional tags, please see here: http://codex.wordpress.org/Conditional_Tags
 */


if (is_page_template("page-templates/static.php")){
    /* Render something here, e.g: */
    render_view('posts/page', 'static');
}
```