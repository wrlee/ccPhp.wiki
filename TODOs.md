# A collection of ideas for improvement

## Use Case
The original approach assumed the creation of a public stub (e.g., index.php) file that directs to an application-specific bootstrap file (e.g., app.php) which links to the framework via ccApp.php. From there, create a ccPageInterface derived class to generate content. To start, that can be contained in one class, extending one of the provided base classes. This is three groups of code, the public code, the app-specific code, and the framework.
* We can simplify this for some scenarios by allowing the content generation class to be the sole application implementation class. It would link to ccApp.php, but a lot of the content of app.php could have default settings which would be implemented in the ccApp.php framework initialization. This would reduce the minimal groups to two, the public code and the framework, for simple applications.
* Since the approach is programmatic, it would be nice to have a structure that directly paralleled HTML structure. 
_I've started this with the **ccHtmlPage** class (which might be renamed to **ccHtmlController**)_

## General
* Clean up requirements/complexity of app.php config file, moving more defaults to ccApp.com.
* Redefine/simplify namespace usage to group all intended "public" classes to be under the same namespace. A separate namespace is for those who are augmenting the framework. And another namespace for "private" implementation.
* Define an organization for components that are added (e.g., Smarty, LessCSS, etc.)
* The namespace and "extras" may require a redefinition of how autoload() should work.
* Consider adding a unified configuration mechanism to enable simple setting (and addition) of application specific values. This may not be necessary since such settings are easily added to the **app.php** file, programmatically (and that is consistent with its approach, anyway).
* Need an Ajax base-class (e.g., ccAjaxController)
* Need a REST base-class (e.g., ccRestController)
* Need to classify namespaces (e.g., \ccPhp\, \ccPhp\Page|Controller\, \ccPhp\Internal\, \ccPhp\Extra\, ...)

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

## ccApp
* Look into using AutoLoad package (by the Doctrine and Symfony folks)
* Add session handling?
* Need a way to set "debug" setting that will cascade thru components.
* Move error handling ccError class and refer through ccApp
* Add on init-log-file(), to output info only when created.
* Add setLogFile(), setAppDir(js)
* Consider a separate "site" object (to allow site specific configuration), currently part of the "app" object.
* Consider moving most of this code to index.php? No. Keep most of this out of public/hacking view
* Do not require application-directory in constructor.
* Clarify Root path vs Root URI (see ccRequest's RootURI)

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
* MODE_PRODUCTION should prevent revealing errors (hide path info)

## ccRequest
* Do not eat URI file extension
* Rather than rely on globals,use constructor's $URI value.
* Enable the isAjax() method to be easily overridden or augmented.
* Add Cookie functions (consider secure-only cookies)
* Add getRequestValues ($_GET+$_POST or $_POST-only, for secure, non-debug)

## ccController
* Add optional parameter to describe how to getMethodFromRequest() to adorn the method name that corresponds to the path component.

## ccChainDispatcher
* Move error handling ccError class and refer through ccApp
* Eliminate filter handling--not sure that it is needed.

## ccHtmlPage
* Reimplement use of begin()/after() to free those up for normal derived-class overriding (call onPreface()/onEpilog() separately, explicitly)
* Define packages, e.g., jQuery, Bootstrap, etc. which will perform the appropriate setup for the corresponding package (include CSS, JS)
* Add meta tag support
* Consider abstracting this by eliminating making body an explicit part of the interface, describing only: preface, content, and epilog. Then allowing augmentation of those three elements by inserting to top and bottom of each. 
