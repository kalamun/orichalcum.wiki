All the templates (or themes) are located inside the _/template_ directory: one folder for each template.

A single template can have several files, there are not a fixed structure to respect except for the following rules:
* You must have a _index.php_, that is the main file parsed by the template engine
* Some functions can refer to some files eventually located into the _inc_ subdirectory: if they do not exists the function will not work.

A complete template can follow this guidelines:
<pre>
/index.php <-- template for pages
/home.php <-- template for the home page
/news.php <-- news
/photogallery.php <-- photogallery
/shop.php <-- e-commerce
/cart.php <-- cart
/private.php <-- private area
/inc/header.php <-- default header
/inc/footer.php <-- default footer
/inc/menu.php <-- default menu structure
</pre>