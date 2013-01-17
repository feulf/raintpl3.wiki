RainTPL 3 require PHP > 5.3 to run. You can install RainTPL in the easy way or the hard way (suggested).

## Installing RainTPL (hard way)
1. Install composer https://github.com/composer/composer
2. Create a composer.json inside your application folder:

    ``` json
    {
        "require": {
            "rain/raintpl": ">=3.0.0"
        }
    }
    ```
3. Open the command line and run the following:

    ``` sh
    $ php composer.phar install
    ```
4. Now create an index.php file and require the autoload.php of Composer:
``` php
    <?php
    require "vendor/autoload.php";
```
5. Configure RainTPL:
``` php
	$config = array(
			"tpl_dir"       => "vendor/rain/raintpl/templates/test/",
			"cache_dir"     => "vendor/rain/raintpl/cache/"
		       );
    Tpl::configure( $configuration );
```
6. Init, assign and draw the template:
``` php
    $t = new Tpl;
    $t->assign('title','Hello!');
    $t->draw('test');
```
That's all. You may want to add the PathReplace plugin to let the template to load the right CSS.


## Install RainTPL (easy way)
1. Download RainTPL from github
2. Extract the package in your web folder
3. Run one of the examples from your browser, example ``http://localhost/raintpl3/example-all.php``. Yes is that easy!! Now you can just go on Use RainTPL the easy way!
4. Now let's start coding:
``` php
    <?php
    // namespace
    use Rain\Tpl;
    require "library/Rain/Tpl.php";
```
5. configure RainTPL
``` php
	$config = array(
			"tpl_dir"       => "templates/",
			"cache_dir"     => "cache/"
		       );
    Tpl::configure( $configuration );
```
6. Init, assign and draw the template
``` php
    $t = new Tpl;
    $t->assign( "title", "Hello World!" );
    $t->assign( "content", "foo" );
    $t->draw( "index" );
```

Now you want to create the file _templates/index.html_:
``` html
   <!DOCTYPE html>
   <html>
   <head>
   <title>{$title}</title>
   </head>
   <body>{$content}</body>
   </html>
```