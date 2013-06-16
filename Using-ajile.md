## Getting Started

Add a `<script>` tag to any HTML page and set its `src` attribute to __ajile__'s location:
```
	<script type="text/javascript" src="path/to/ajile/com.iskitz.ajile.js"></script>
```

## Loading Scripts

__ajile__ provides both [Automatic](#automatic-script-load) and [Manual](#manual-script-loading) script loading.

### Automatic Script Loading

Automatic script loading is done via [shared](#shared-launch-script) and [page](#page-launch-scripts) launch scripts.

#### Shared Launch Script

The shared launch script allows multiple pages to use the same code when launched. It's the `index.js` script that shares __ajile__'s location (i.e. `path/to/ajile/index.js`). When launching multiple pages that use the same __ajile__ location, that shared `index.js` script is automatically loaded for each page.

Shared launch script functionality is on by default but can be turned off by setting the `mvcshareoff` launch option in __ajile__'s `script` tag's src:
```
	<script type="text/javascript" src="path/to/com.iskitz.ajile.js?mvcshareoff"></script>
```
To turn on shared launch script functionality, either remove the `mvcshareoff` launch option or replace it with `mvcshare`.

#### Page Launch Scripts

Page launch scripts allow page-specific code to be automatically loaded whenever a page is launched. These scripts share their page's location and name (i.e. `/my/Page.js` for `/my/Page.htm`). 

Page launch script functionality is on by default but can be turned off by setting the `mvcoff` launch option in __ajile__'s `script` tag's src:
```
	<script type="text/javascript" src="path/to/com.iskitz.ajile.js?mvcoff"></script>
```
To turn on page launch script functionality, either remove the `mvcoff` launch option or replace it with `mvc`.

__FYI__: __ajile__'s [API Examples Page](http://ajile.net/play/api/index.htm) uses its own [page launch script](http://ajile.net/play/api/index.js). 

### Manual Script Loading

Manual script loading loading is done via __ajile__'s [Load()](http://ajile.net/learn/api/Directives.htm#Load) API:
```
	Load ("http://ajile.iskitz.com/examples/scripts/LoadExample.js");
```

In the above example the `LoadExample.js` script is dynamically loaded into the current page. The `Load()` API provides a way for a script (inline or external) to programmatically load any JavaScript file or code fragment. It eliminates the need to manually modify pages each time their script list changes. It allows using JavaScript rather than HTML to define exactly which scripts are loaded at runtime.

## Modules
__ajile__ provides APIs for [defining namespaces](#defining-a-namespace), modules and their dependencies. 

### Defining a Namespace

The [Namespace()](http://ajile.net/learn/api/Directives.htm#Namespace) API enables defining namespaces. The following example demonstrates its use:
```
	Namespace ("com.iskitz.ajile.examples");

	com.iskitz.ajile.examples.NamespaceExample = function()
	{
		alert("This is the NamespaceExample!");
	};
```
In the above example the `com.iskitz.ajile.examples` namespace is created and the `NamespaceExample` module is added to it. A reversed domain name is used as the namespace to assure that the module is uniquely named. The ability to uniquely identify modules is especially important when using multiple modules from varied sources within the same page or site.

When working with modules within an Intranet or non-Internet environment, it may be sufficient to use simpler namespaces. __ajile__ provides the flexibility to create as simple or as complex a namespace as desired.

### Packaging a Module

Once a module is created as shown in the [Defining a Namespace](#defining-a-namespace) section, it must be packaged so that it can be included or imported. __ajile__ supports packaging _By File Name_ and _By File Path_.


#### By File Name

To package the `NamespaceExample` module shown in the [Defining a Namespace](#defining-a-namespace) section _By File Name_, save the module's source code in a file named: `com.iskitz.ajile.examples.NamespaceExample.js`

Next, place that file in the same directory as the __ajile__ module as follows:
```
	< ajile path >/com.iskitz.ajile.examples.NamespaceExample.js
```
__NOTE:__ __ajile__ supports naming the file using any valid operating system filename character in place of the dot (.) character except immediately before the file's extension i.e.: `com_iskitz_ajile_examples_NamespaceExample.js`

#### By File Path

To package the `NamespaceExample` module shown in the [Defining a Namespace](#defining-a-namespace) section _By File Path_, save the `NamespaceExample` module's source code in a similarly named file within the __ajile__ module's directory as shown here:
```
	< ajile path >/com/iskitz/ajile/examples/NamespaceExample.js
```
### Importing a Module

As effective as namespaces are for interoperability, they can complicate development by requiring the use of long module names. __ajile__ addresses this issue by providing the [Import()](http://ajile.net/learn/api/Directives.htm#Import) API.

#### The Import() API provides these key benefits:

+ Simple names to reference uniquely named JavaScript modules.
+ Simple definition of JavaScript module dependencies.
+ Simple programmatic loading of external JavaScript modules.

##### Example

The following code demonstrates using the `Import()` API:
```
	Import ("com.iskitz.ajile.examples.Complex");

	function testImport()
	{
		var complex = new Complex();
		complex.sayHello();
	}
```
The `Import()` API in the code above indicates that there is a dependency that must be imported. The externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module is automatically imported and made accessible via its short name, `Complex`. The imported `Complex` module is then used by the `testImport` function.

##### Complex Module

The following is the content of the `Complex` module:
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
The `Import()` API used in the code above automatically imports the externally defined `com.iskitz.ajile.examples.Simple.js` JavaScript module then makes it available via its short name `Simple.`

##### Simple Module

The following is the content of the `Simple` module:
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
### Importing with Aliases

When importing multiple modules it is possible to encounter naming conflicts. __ajile__ provides the [ImportAs()](http://ajile.net/learn/api/Directives.htm#ImportAs) API as a solution to this problem.

The `ImportAs()` API provides two benefits in addition to those provided by the `Import()` API:

+ Flexibility to import a module using any un-used short name.
+ Ability to handle naming conflicts by assigning aliases to similarly named modules.

#### Example

The following code demonstrates using the `ImportAs()` API to handle module naming conflicts:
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
In the code above, two modules with the identical short name `Complex` are imported. The Import API automatically imports the externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module as is. The ImportAs API also automatically imports the externally defined `com.iskitz.ajile.examples.ambiguity.Complex.js` JavaScript module but performs the extra step of assigning it the `AComplex` alias.

By assigning the `AComplex` alias to the imported  `com.iskitz.ajile.examples.ambiguity.Complex` module, the `testAmbiguity()` function is able to reference both modules without encountering naming conflicts.

##### AComplex Module

The following is the content of the `AComplex` module:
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