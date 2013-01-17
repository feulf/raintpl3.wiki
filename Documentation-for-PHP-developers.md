RainTPL 3 require PHP > 5.3 to run. You can install RainTPL in the easy way or the hard way (suggested).

## Install RainTPL (easy way)
1. Download RainTPL from github

2. Extract the package in your web folder

3. Run one of the examples from your browser, example ``http://localhost/raintpl3/example-all.php``. Yes is that easy!!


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
3. Run the following code

    ``` sh
    $ php composer.phar install
    ```

4. Run one example of RainTPL with your browser: ```http://localhost/raintpl3/example.php```


## Quickstart
After you installed RainTPL you can run an example or you can start writing your first script. 
1. use the namespace Rain\Tpl
``` php
    <?php
    // namespace
    use Rain\Tpl;
```
2. include the main class:
``` php
    require "library/Rain/Tpl.php";
```
3. configure the class
``` php
	$config = array(
			"tpl_dir"       => "templates/",
			"cache_dir"     => "cache/"
		       );

    Tpl::configure( $configuration );
```
4. instantiate the object
``` php
    $t = new Tpl;
```
5. assign the values
``` php
    $t->assign( "title", "Hello World!" );
    $t->assign( "content", "foo" );
```
6. print the template 
``` php
    $t->draw( "index" );
```

Obviously you need to create the file _templates/index.html_, that can looks as follow:
``` html
   <!DOCTYPE html>
   <html>
   <head>
   <title>{$title}</title>
   </head>
   <body>{$content}</body>
   </html>
```
