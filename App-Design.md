The IdleLands app (web, mobile, etc) will have to follow a specific design to maximize code reuse. The packages it will be split into are as follows:

* IdleLands.Core - this is the common services and directives to be shared across all of the apps.
* IdleLands.Mobile - this will include the Core package and have its own services, directives, views, and styles
* IdleLands.Web - this will include the Core package and have its own services, directives, views, and styles
* IdleLands.Desktop - likely, this will just be Web packaged for a desktop view.

The website will also be structured differently. The different domains will be as follows:

* idle.land - a static info site about the game, possibly including the blog.
* web.idle.land - the web app for idlelands
* global.idle.land - the place where you go to see global stats, etc