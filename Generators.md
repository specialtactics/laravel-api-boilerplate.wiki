# Generators
Some generators were changed in this boilerplate, to facilitate the API functionality that has been added.

Here is a list of modified generators, and what has been added;

## controller.plain (make:controller)

This has been re-written to extend the BaseController (or BaseChildController) in the App namespace, and has two things defined by default

* **$model** - Every controller will generally be associated with one model, and this should always be defined in the controller as per generated example.
* **$parentModel** - If you are using the child restful controller, then this defines the parent model of the main model associated with this controller. If you are not using the child restful controller, then this should be removed.
* **$transformer** - If the controller wishes to impose a transformer that is different from the base transformer, and model transformer, this can be done by defining it here. Most controllers should not need this, and it can be removed entirely if not used.

If you wish to override any of the restful route functions, then you can do so here or in the base controller in your App\Http\Controllers namespace. Have a look at the restful controller implementations to get started.

## model (make:model)

The restful model is a key component of the API boilerplate. A model directly represents a given resource type in the system. Many things 