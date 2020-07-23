# Autoloaded Functions

**Location:** /main/functions.php

These functions are loaded by the bootstrap and are available throughout your application


## load_class($class, $ext = false)

This function checks if a class exists, and includes it from either the core class or the provided extension class folder.


## loader($file, $data = [])

This is the function that allows Vogon to include Controllers, Models, and Views.

It uses variable variables to declare the provided data items as variables within its own scope. This makes it easy to pass variables into the documents without having to declare them as global within. It also declares the $db variable as a global so that you always have access to the database. (**Note:** In future versions I may remove this, preferring instead to only include $db in model objects to help enforce the idea that only models should be directly accessing the database)


## load_view(/load_model(/load_controller($document, $data = [], $ext = false)

These three functions invoke loader() with the provided $data from the appropriate folders, either in main, or within the given extension. This makes it easy to invoke items without constantly writing out full paths, instead of loader(ROOT.'main' . DIRECTORY_SEPARATOR . 'controller' . DIRECTORY_SEPARATOR . 'controller.example.php', []), you can simply invoke load_controller('example', []);


## debug_d($var)

This is a simple variable dump function. I put it in every project I do in every framework I touch, just in case I need to see the state of variables at various points and only have access to watching the output.


## dir_contents($dir, $ext_filter = false)

When working with the filesystem, I frequently have to filter out the '.' and '..' entries scandir() returns, and filter out various extensions (like if I'm looking for image formats), so this function just does that and returns a sorted list of the results.


## get_slug_part($requested = 'ext', $slug = false)

This function is a necessity because of how the router functions, and the fact that Vogon tries to be smart about being installed as Root or inside a directory.

The way it works is it removes the URI constant from the provided slug (or from the $_SERVER['REQUEST_URI'], if one is not provided), and then provides the slug piece requested. Slugs can be constructed on a per controller, per extension basis, but the router does use $slug[0] to determine which controller to load, so controllers should vary their logic based on $slug[1] or greater.

**Example:**
Vogon in installed inside a website at http://example.com/vogon, the URI would be /vogon. The users loads http://example.com/vogon/test/data
The router when seeing the request loads the controller linked to get_slug_part(0) = 'test', and that controller can vary its logic based on get_slug_part(1) = 'data'


## build_slug($uri, $params = [], $ext = false)

This function builds URI Constant inclusive slugs. Using the ext_primary field in the route database table, it can build hrefs based on the selected route. This makes it easy to build absolute links the update when routes are changed or moved. Additionally, it will encode and build $_GET parameters for the slug, should you choose to provide them.

This exists because I've had a lot of clients not like that their website was administrated at /admin, and would rather it be branded, or obscure for automated bot reasons. Additionally, it just makes the whole process much more modular.


## get_var($var_name, $format='string')

This function gets variables saved to the var database table. It can fetch strings (or anything that doesn't need to be unserialized) and does by default, or arrays (which it will unserialize). It's up to the developer to specify which it should be fetching.


## put_var($var_name, $value, $format = 'string')

This function puts variables into the var database table. If a variable with that name already exists in the table, it will update the existing entry.


## slugify($content)

This takes the provided string and replaces any non-url safe characters with '_' and then compresses multiple '_'s into a single '_'. It's a quick and dirty way to turn provided strings into something that can be used to reference it from a URI.


## nice_data($date)

Format the provided int or strtotime() compatible string to the U.S. user preferred m/d/Y g:ia format


## db_date($date)

Format the provided int or strtotime() compatible string to the DATETIME Y-m-d H:i:s format.


## recursiveScan($loc, $all = false)

Scan a directory and all sub directories for files. Default behavior with the $all flag as false is to only return .php files. Set this to true to return all files regardless of extension.