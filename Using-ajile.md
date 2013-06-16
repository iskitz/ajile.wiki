*   [Getting Started](Using-ajile#start)
*   [Loading Scripts](Using-ajile#loading)
    *   [Automatically](Using-ajile#auto)
        *   [Shared Launcher](Using-ajile#shared-launcher)
        *   [Page Launcher](Using-ajile#page-launcher)
    *   [Manually](Using-ajile#manual)
*   [Modules](Using-ajile#modules)
    *   [Defining a Namespace](Using-ajile#namespace)
    *   [Defining a Module](Using-ajile#module)
    *   [Packaging a Module](Using-ajile#packaging)
        *   [By File Name](Using-ajile#file-name)
        *   [By File Path](Using-ajile#file-path)
    *   [Module Importing](Using-ajile#import)
    *   [Module Importing with Aliases](Using-ajile#importas)

<h2 id="start">Getting Started</h2>

Add this `<script>` tag to any HTML page and set its `src` attribute to __ajile__'s location:
```
	<script type="text/javascript" src="path/to/ajile/com.iskitz.ajile.js"></script>
```

<h2 id="loading">Loading Scripts</h2>

__ajile__ provides both [Automatic](Using-ajile#auto) and [Manual](Using-ajile#manual) script loading.

<h3 id="auto">Automatic Script Loading</h3>

Automatic script loading uses [shared](Using-ajile#shared-launcher) and [page](Using-ajile#page-launcher) launcher scripts.

<h4 id="shared-launcher">Shared Launcher</h4>

The shared launcher is the `index.js` script at __ajile__'s location (i.e. `path/to/ajile/index.js`). It automatically loads the same code when launching multiple pages that use the same __ajile__ location. It's enabled by default but can be disabled by setting the [mvcshareoff](http://ajile.net/learn/api/Options.htm#mvcshare) launch option in __ajile__'s `<script>` tag's src:
```
	<script type="text/javascript" src="path/to/com.iskitz.ajile.js?mvcshareoff"></script>
```
To re-enable it, remove the [mvcshareoff](http://ajile.net/learn/api/Options.htm#mvcshare) launch option or replace it with [mvcshare](http://ajile.net/learn/api/Options.htm#mvcshare).

_**TIP**: The shared launcher is useful for loading common code like social widgets and analytics across multiple pages within a site. When scripts need to be added to or removed from all pages they can be changed in the shared `index.js` script without needing to update any of the pages using them._

<h4 id="page-launcher">Page Launchers</h4>

Page launchers allow page-specific code to be automatically loaded whenever a page is launched. These scripts share their page's location and name (i.e. `/my/Page.js` for `/my/Page.htm`). Page launchers are useful for separating a page's script from its HTML and creating a central location for managing a page's script(s).

Page launchers are enabled by default but can be disabled by setting the [mvcoff](http://ajile.net/learn/api/Options.htm#mvc) launch option in __ajile__'s `script` tag's src:
```
	<script type="text/javascript" src="path/to/com.iskitz.ajile.js?mvcoff"></script>
```
To re-enable page launch scripts remove the [mvcoff](http://ajile.net/learn/api/Options.htm#mvc) launch option or replace it with [mvc](http://ajile.net/learn/api/Options.htm#mvc).

_**FYI**: **ajile**'s [API Examples page (api/index.htm)](http://ajile.net/play/api/index.htm) uses its own [page launcher (api/index.js)](http://ajile.net/play/api/index.js)._

<h3 id="manual">Manual Script Loading</h3>

Manual script loading loading is done via __ajile__'s [Load()](http://ajile.net/learn/api/Directives.htm#Load) API:
```
	Load ("http://ajile.iskitz.com/examples/scripts/LoadExample.js");
```

In the above example the `LoadExample.js` script is dynamically loaded into the current page. The [Load()](http://ajile.net/learn/api/Directives.htm#Load) API provides a way for a script (inline or external) to programmatically load any JavaScript file or code fragment. It eliminates the need to manually modify pages each time their script list changes. It allows using JavaScript rather than HTML to define exactly which scripts are loaded at runtime.

<h2 id="modules">Modules</h3>

__ajile__ provides APIs for [defining namespaces](Using-ajile#defining-a-namespace), modules and their dependencies. 

<h3 id="namespace">Defining a Namespace</h3>

The [Namespace()](http://ajile.net/learn/api/Directives.htm#Namespace) API enables defining namespaces.
```
	Namespace ("com.iskitz.ajile.examples");	// Creates the following globally accessible
	com;						// com namespace,
	com.iskitz;					// com.iskitz namespace,
	com.iskitz.ajile;				// com.iskitz.ajile namespace, and
	com.iskitz.ajile.examples;			// com.iskitz.ajile.examples namespace objects.
```

<h3 id="module">Defining a Module</h3>

The [Namespace()](http://ajile.net/learn/api/Directives.htm#Namespace) API shown in the [Defining a Namespace](Using-ajile#namespace) section above can be used to create namespaces for storing modules.
```
	Namespace ("com.iskitz.ajile.examples");			// Creates a global namespace

	com.iskitz.ajile.examples.NamespaceExample = function()		// Adds a module to that namespace
	{
		alert("This is the NamespaceExample!");			// The module shows a popup message
	};
```
In the example above, the `com.iskitz.ajile.examples` namespace is created and the `NamespaceExample` module, a function, is added to it. A reversed domain name is used as its namespace to assure that the module is uniquely named. The ability to identify individual modules is especially important when using multiple modules from varied sources within the same page or site.

When working with modules within an Intranet or non-Internet environment, it may be sufficient to use simpler namespaces. __ajile__ provides the flexibility to create namespaces of any desired depth.

<h3 id="packaging">Packaging a Module</h3>

Once a module is created as shown in the [Defining a Namespace](Using-ajile#namespace) section, it must be packaged so that it can be included or imported. __ajile__ supports packaging [By File Name](Using-ajile#by-file-name) and [By File Path](Using-ajile#by-file-path).

<h4 id="file-name">By File Name</h4>

To package the `NamespaceExample` module shown in the [Defining a Namespace](Using-ajile#namespace) section _by file name_, save the module's source code in a file named: `com.iskitz.ajile.examples.NamespaceExample.js`

Next, place that file in the same directory as the __ajile__ module as follows:
```
	< ajile path >/com.iskitz.ajile.examples.NamespaceExample.js
```
_**FYI:** **ajile** supports naming the file using any valid operating system filename character in place of the dot (.) character except immediately before the file's extension i.e.: `com_iskitz_ajile_examples_NamespaceExample.js`_

<h4 id="file-path">By File Path</h4>

To package the `NamespaceExample` module shown in the [Defining a Namespace](Using-ajile#namespace) section _by file path_, save the `NamespaceExample` module's source code in a similarly named file within the __ajile__ module's directory as shown here:
```
	< ajile path >/com/iskitz/ajile/examples/NamespaceExample.js
```
<h3 id="import">Importing a Module</h3>

As effective as namespaces are for interoperability, they can complicate development by requiring the use of long module names. __ajile__ addresses this issue by providing the [Import()](http://ajile.net/learn/api/Directives.htm#Import) API.

#### The [Import()](http://ajile.net/learn/api/Directives.htm#Import) API provides these key benefits:

+ Simple names to reference uniquely named JavaScript modules.
+ Simple definition of JavaScript module dependencies.
+ Simple programmatic loading of external JavaScript modules.

#### Example
```
	Import ("com.iskitz.ajile.examples.Complex");

	function testImport()
	{
		var complex = new Complex();
		complex.sayHello();
	}
```
The [Import()](http://ajile.net/learn/api/Directives.htm#Import) API in the code above indicates that there is a dependency that must be imported. The externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module is automatically imported and made accessible via its short name, `Complex`. The imported `Complex` module is then used by the `testImport` function.

#### The Complex Module
```
	Namespace ("com.iskitz.ajile.examples");
	Import    ("com.iskitz.ajile.examples.Simple");

	com.iskitz.ajile.examples.Complex = function()
	{
		var simple = new Simple();

		this.sayHello = function sayHello()
		{
			var message = "Hello World!\n\nThis is a " + this.toString()
				    + " object that imported and is\nusing a "
				    + simple.toString() + " object!"
				    ;
			alert(message);
		};

		this.toString = function toString()
		{
			return "[Complex]";
		};
	};
```
The [Import()](http://ajile.net/learn/api/Directives.htm#Import) API used in the code above automatically imports the externally defined `com.iskitz.ajile.examples.Simple.js` JavaScript module then makes it available via its short name `Simple.`

#### The Simple Module
```
	Namespace ("com.iskitz.ajile.examples");

	com.iskitz.ajile.examples.Simple = function()
	{
		this.toString = function toString()
		{
			return "[Simple]";
		};
	};
```
<h3 id="importas">Importing with Aliases</h3>

When importing multiple modules it is possible to encounter naming conflicts. __ajile__ provides the [ImportAs()](http://ajile.net/learn/api/Directives.htm#ImportAs) API as a solution to this problem.

The [ImportAs()](http://ajile.net/learn/api/Directives.htm#ImportAs) API provides two benefits in addition to those provided by the [Import()](http://ajile.net/learn/api/Directives.htm#Import) API:

+ Flexibility to import a module using any un-used short name.
+ Ability to handle naming conflicts by assigning aliases to similarly named modules.

#### Example: Handling module name conflicts:
```
	Import   ("com.iskitz.ajile.examples.Complex");
	ImportAs ("AComplex", "com.iskitz.ajile.examples.ambiguity.Complex");

	function testAmbiguity()
	{
		var complex = new Complex();
		complex.sayHello();

		var aComplex = new AComplex();
		aComplex.sayHello();

		return false;
	}
```
In the code above, two modules with the identical short name `Complex` are imported. The [Import()](http://ajile.net/learn/api/Directives.htm#Import) API automatically imports the externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module as is. The [ImportAs()](http://ajile.net/learn/api/Directives.htm#ImportAs) API also automatically imports the externally defined `com.iskitz.ajile.examples.ambiguity.Complex.js` JavaScript module but performs the extra step of assigning it the `AComplex` alias.

By assigning the `AComplex` alias to the imported  `com.iskitz.ajile.examples.ambiguity.Complex` module, the `testAmbiguity()` function is able to reference both modules without encountering naming conflicts.

#### The AComplex Module
```
	Namespace ("com.iskitz.ajile.examples.ambiguous");
	Import    ("com.iskitz.ajile.examples.Simple");

	com.iskitz.ajile.examples.ambiguous.Complex = function()
	{
		var simple = new Simple();

		this.sayHello = function sayHello()
		{
			var message = "Hello World!\n\nThis is an ambiguous " + this.toString()
				    + " object that\nimported and is using a "
				    + simple.toString() + " object!"
				    ;
			alert(message);
		};

		this.toString = function toString()
		{
			return "[Complex]";
		};
	};
```