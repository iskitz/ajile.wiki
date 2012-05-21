
## Setup

Ajile can be used with both inline scripts and external scripts, but is most effective when using external scripts.

+ To begin using Ajile, first include it within a web page as follows:

	`<script type="text/javascript" src="path/to/com.iskitz.ajile.js"></script>`

+ Next, create an external script file with the same name as the web page (i.e. `MyPage.js` if the web page is named `MyPage.htm`); doing this triggers Ajile's MVC support. Ajile will now automatically load this external script whenever the web page is loaded.

+ When Ajile is used without external scripts its MVC support should be explicitly disabled by changing its script tag in the web page as follows:

	`<script type="text/javascript" src="path/to/com.iskitz.ajile.js?mvcoff,mvcshareoff"></script>`


## Loading a Script

Ajile provides the `Load` directive for loading arbitrary scripts. The following example demonstrates its use:

	Load ("http://ajile.iskitz.com/examples/scripts/LoadExample.js";);

In the above example the `LoadExample.js` script is dynamically loaded into the current web page. The `Load` directive provides a way for a script (inline or external) to programmatically load any JavaScript file or code fragment. It eliminates the need to continuously modify web pages every time their script list changes. The `Load` directive gives scripts the power to define exactly which scripts get loaded at runtime.


## Defining a Namespace

Ajile provides the `Namespace` directive for defining namespaces. The following example demonstrates its use:

	Namespace ("com.iskitz.ajile.examples");

	com.iskitz.ajile.examples.NamespaceExample = function()
	{
		alert("This is the NamespaceExample!");
	};

In the above example the `com.iskitz.ajile.examples` namespace is created and the `NamespaceExample` module is added to it. A reversed domain name is used as the namespace to assure that the module is uniquely named. The ability to uniquely identify modules is especially important when using multiple modules from varied sources within the same page or site.

When working with modules within an Intranet or non-Internet environment, it may be sufficient to use simpler namespaces. Ajile provides the flexibility to create as simple or as complex a namespace as desired.


## Packaging a Module

Once a module is created as shown in the __Defining a Namespace__ section, it must be packaged so that it can be included or imported. Ajile supports packaging By File Name and By File Path.


### By File Name

To package the `NamespaceExample` module shown in the __Defining a Namespace__ section By File Name, save the module's source code in a file named: `com.iskitz.ajile.examples.NamespaceExample.js`

Next, place that file in the same directory as the Ajile module as follows:

	< ajile path >/com.iskitz.ajile.examples.NamespaceExample.js

__NOTE:__ Ajile supports naming the file using any valid operating system filename character in place of the dot (.) character except immediately before the file's extension i.e.: `com_iskitz_ajile_examples_NamespaceExample.js`

### By File Path

To package the `NamespaceExample` module shown in the __Defining a Namespace__ section By File Path, save the `NamespaceExample` module's source code in a similarly named file within the Ajile module's directory as shown here:

	< ajile path >/com/iskitz/ajile/examples/NamespaceExample.js

## Importing a Module

As effective as namespaces can be in promoting interoperability, they can complicate development by requiring the use of long module names. Ajile addresses this issue by providing the `Import` directive.

### The Import directive provides these key benefits:

+ Simple names to reference uniquely named JavaScript modules.
+ Simple definition of JavaScript module dependencies.
+ Simple programmatic loading of external JavaScript modules.

### Example

The following code demonstrates how the `Import` directive is used:

	Import ("com.iskitz.ajile.examples.Complex");

	function testImport()
	{
		var complex = new Complex();
		complex.sayHello();
	}

The `Import` directive in the code above indicates that there is a dependency that must be imported. The externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module is automatically imported and made accessible via its short name, `Complex`. The imported `Complex` module is then used by the `testImport` function.

#### Complex Module

The following is the content of the `Complex` module:

	Namespace ("com.iskitz.ajile.examples");
	Import    ("com.iskitz.ajile.examples.Simple");

	com.iskitz.ajile.examples.Complex = function()
	{
		var simple = new Simple();

		this.sayHello = function sayHello()
		{
			var message = "Hello World!\n\nThis is a " + this.toString()
							+ " object that imported and is\nusing a "
							+ simple.toString() + " object!";

			alert(message);
		};

		this.toString = function toString()
		{
			return "[Complex]";
		};
	};


The `Import` directive in the code above automatically imports the externally defined `com.iskitz.ajile.examples.Simple.js` JavaScript module then makes it available via its short name `Simple.`

#### Simple Module

The following is the content of the `Simple` module:

	Namespace ("com.iskitz.ajile.examples");

	com.iskitz.ajile.examples.Simple = function()
	{
		this.toString = function toString()
		{
			return "[Simple]";
		};
	};

## Importing with Aliases

When importing multiple modules it is possible to encounter naming conflicts. Ajile provides the `ImportAs` directive as a solution to this problem.

The `ImportAs` directive provides two benefits in addition to those provided by the `Import` directive:

+ Flexibility to import a module using any un-used short name.
+ Ability to handle naming conflicts by assigning aliases to similarly named modules.

### Example

The following code demonstrates how the `ImportAs` directive can be used to handle module naming conflicts:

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

In the code above, two modules with the identical short name `Complex` are imported. The Import directive automatically imports the externally defined `com.iskitz.ajile.examples.Complex.js` JavaScript module as is. The ImportAs directive also automatically imports the externally defined `com.iskitz.ajile.examples.ambiguity.Complex.js` JavaScript module but performs the extra step of assigning it the `AComplex` alias.

By assigning the `AComplex` alias to the imported  `com.iskitz.ajile.examples.ambiguity.Complex` module, the `testAmbiguity()` function is able to reference both modules without encountering naming conflicts.

#### AComplex Module

The following is the content of the `AComplex` module:

	Namespace ("com.iskitz.ajile.examples.ambiguous");
	Import    ("com.iskitz.ajile.examples.Simple");

	com.iskitz.ajile.examples.ambiguous.Complex = function()
	{
		var simple = new Simple();

		this.sayHello = function sayHello()
		{
			var message = "Hello World!\n\nThis is an ambiguous " + this.toString()
							+ " object that\nimported and is using a "
							+ simple.toString() + " object!";
			alert(message);
		};

		this.toString = function toString()
		{
			return "[Complex]";
		};
	};
