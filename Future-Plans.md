# Version 1
 * Various improvements
 * Low hanging fruit
 * More functionality
 * Especially PUT implementation
 * Tackle getAll stuff
 ** Add filtering
 ** Add sorting
 ** Make pagination more configurable (ie. specify perPage in the controller for a route)
 *** Suggestion is to make it a static on the controller
 ** Add optional relation includes
 * Add extensive automated testing

# Version 2
 * Authentication rework
 * Add passport and/or https://auth0.com/docs/getting-started/overview

# Further down the track
* Rewrite of underlying dingo functionality to achieve compatibility with Laravel Router
* Look at more permissions options, eg. https://github.com/spatie/laravel-permission
* Look at automated docs generation (either blueprint and/or openapi)



