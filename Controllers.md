# Application Logic

Controllers in Vogon should control what models and views are loaded in reaction to user navigation or input.

There should be fewer controllers in your project than views or models so they should have a One to Many relationship.

Controllers should be named "controller.[name].php" and placed either in the "/main/controller" directory or a "/main/ext/[extension]/controller" directory.


## Good Controllers Don't

* Directly access the database.
* Directly manipulate data
* Create output of any kind

## Good Controllers Do

* Load models to manipulate, retrieve, or sanitize data
* Load views to create output
* Evaluate which of each to load based on user provided information or navigation

***

If you follow the above rules, it should drive you to keep complicated If and Switch statements confined solely to controller files, making it relatively easy to keep models and views dedicated to one particular task. This improves readability of the documents, and makes them far easier to maintain.