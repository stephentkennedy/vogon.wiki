# Data Logic

Models in Vogon should fetch, format, or otherwise sanitize and manipulate data.

There will likely be as many models in your project as you have data transformations, so there most likely be more models than controllers in your project.

Additionally, for readability you should try to confine a model file to one single task on the data. How complex a "task" should be is up to you, but the shorter your average file is, the easier it will be to read and maintain (though having too many models may make it harder to find the model you're looking for if you don't know its name)

Models should be named "model.[name].php" and placed either in the "/main/model" directory or in a "/main/ext/[extension]/model" directory.

## Good Models Don't

* Vary functionality based on user input or navigation
* Create output of any kind

## Good Models Do

* Act modular and independently of what controller loads them
* Return data

***

While model documents are written in procedural code, they are always executed inside a function, so don't forget to include a return statement to pass your data back to the controller that called your model. The best models are modular and able to be called from any location in your project to do their defined task, so try to avoid requiring specific data to function, but instead accept generic types and data.