* Clean up requirements/complexity of app.php config file, moving more defaults to ccApp.com.
* Redefine/simplify namespace usage to group all intended "public" classes to be under the same namespace. A separate namespace is for those who are augmenting the framework. And another namespace for "private" implementation.
* Define an organization for components that are added (e.g., Smarty, LessCSS, etc.)
* The namespace and "extras" may require a redefinition of how autoload() should work.
* Consider adding a unified configuration mechanism to enable simple setting (and addition) of application specific values. This may not be necessary since such settings are easily added to the **app.php** file, programmatically (and that is consistent with its approach, anyway).

## app.php

* Consider a separate "site" object (to allow site specific configuration),
currently part of the "app" object.
* Consider moving most of this code to index.php? No. Keep most of this 
out of public/hacking view

### Things I need to do soon:
* Add example of DB/model component (Doctrine? RedBean?)
* Add internal "redirection" support
* Allow site paths to auto-generate paths. 
* Debugging/tracing component (work in progress: ccTrace
* Move error handling ccError class and refer through ccApp?

### Things I dunno how to do:
* Need for session support?
* Page caching 
* ob_start() support
* Create structure of simple front-end event mapping to support here.
* CSS and JS compression/minimization support for production mode. 
* Single ccApp.setDebug() setting that will cascade thru components.
* Logging support.
* Reconsider DevMode handling (rename to AppMode). 
* Need a way to set "debug" setting that will cascade thru components.
* Look into using AutoLoad package (by the Doctrine and Symfony folks)?
* MODE_PRODUCITON should prevent revealing errors (hide path info)
