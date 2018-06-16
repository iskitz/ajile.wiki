+ 2013.07.18: [__ajile 2.1.7__](http://prdownloads.sourceforge.net/ajile/ajile.2.1.7.zip?download)
	+ __Improved:__ `cloak`: Only cloaks `com.ajile.*` DOM script elements when `debug` is disabled.
	+ __Improved:__ `cloak`: Only cloaks JS objects when `cloak` is off or `debug` is disabled.
	+ __Improved:__ `debug`: More detailed import and notification logging.
	+ __Improved:__ `debug`: More legible log output via reformatted single-line entries.
	+ __Improved:__ `override`: Correctly applies `override` launch option during initialization.
	+ __Improved: Support:__ MSIE 4.01: Using synchronous calls since `setTimeout()` doesn't support function references.
	+ __Improved: Internal:__ `AddImportListener()`: Generic listener protected against spoofing.
	+ __Improved: Internal:__ `AddImportListener()`: Generic listener no longer creates an unnecessary `ImportThread`.
	+ __Improved: Internal:__ `handleImported()`: No longer sends notifications for internal and undefined aliases.
	+ __Improved: Internal:__ `ImportThread`: Avoids redundant listening by stopping existing threads before starting new ones.
	+ __Improved: Internal:__ `ImportThread`: Requests CPU time less frequently.
	+ __Improved: Internal:__ Fixed unintended exposure of `cloakObjectToggler()` to the global scope.
	+ __Improved: Internal:__ `log()` no longer requires the caller parameter.
	+ __Improved: Internal:__ Renamed `completeImports()` to `handleImports()` and moved closer to other `handleImport*()` functions.
	+ __Improved: Internal:__ Renamed `notifyImportListeners()` to `notifyAll()`.
	+ __Improved: Internal:__ Renamed `notifyImportListener()` to `notifyOne()`.
	+ __Improved: Internal:__ Renamed `notifyImporter()` to `notifyOne()`.
	+ __Improved: Internal:__ Updated whitespace & other formatting in `AddImportListener()`, `handleImport*()`, and `log*()`.

***

+ 2013.03.11: [__ajile 1.9.9__](http://prdownloads.sourceforge.net/ajile/ajile.1.9.9.zip?download)
	+ __Improved:__ `Ajile.AddImportListener()`: Fixed bug that caused notifications for modules, namespaces and global properties that were removed without using `Ajile.Unload()`.
	+ __Improved: Tests:__ `Ajile.RemoveImportListener()`: Fixed bug where modules not removed after their tests completed, were polluting subsequent tests and causing intermittent failures.

***

+ 2013.02.19: [__ajile 1.9.8__](http://prdownloads.sourceforge.net/ajile/ajile.1.9.8.zip?download)
	+ __Improved: Compatibility: MSIE:__ Fixed bug caused by IE's disallowing deletion of global members.
	+ __Improved: Compatibility: MSIE 5.01:__ Replaced all non-`for-in` `in` statements.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Fixed bug that caused listeners to not be removed.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Fixed bug that caused listeners to be notified despite being removed.
	+ __Improved:__ Cloaked objects' `toString()` returns "cloaked".
	+ __Improved: Play: API Examples:__ Fixed bug in "Using a Wildcard Import" example.
	+ __Improved: Tests: Compatibility: MSIE:__ `Ajile.RemoveImportListener()` correctly handles single-level namespaces.
	+ __Improved: Tests: Compatibility: MSIE:__ `Ajile.Unload()` correctly handles single-level namespaces.
	+ __Improved: Tests: Compatibility: MSIE:__ `Ajile.Unload()` correctly handles `Ajile` namespace.
	+ __Improved: Tests: Compatibility: MSIE:__ `Import()` correctly handles single-level namespaces.
	+ __Improved: Tests: Compatibility: MSIE:__ `Namespace()` correctly handles single-level namespaces.

***

+ 2013.02.12: [__ajile 1.9.3__](http://prdownloads.sourceforge.net/ajile/ajile.1.9.3.zip?download)
	+ __New:__ `Ajile.AddImportListener()`: Notifications provide an object that contains references to the imported module's name, value and [internal] callback plus an error field [not yet supported] for any errors that occurred. For backwards compatibility, the notification object evaluates to the imported item's name when treated as a string.
	+ __New: Tests:__ Upgraded to jasmine 1.3.1.
	+ __New: Tests:__ `Ajile.RemoveImportListener()`: Added tests for all listener types (global property, `Import`, `ImportAs`, `Include`, and multi-item).
	+ __New: Tests:__ `Ajile.RemoveImportListener()`: Moved to its own test suite module and added tests for all listener types (global property, `Import`, `ImportAs`, `Include`, and multi-item).
	+ __New: Tests:__ `Ajile.Unload()`: Added single-level namespaced module test.
	+ __Improved:__ `Ajile.AddImportListener()`: Fixed bug that added generic listeners as internal listeners when used as `(alias = Ajile.AddImportListener)(...)`.
	+ __Improved:__ `Ajile.AddImportListener()`: Stops listening for an imported item immediately after it's successfully imported instead of waiting for the listener to timeout.
	+ __Improved: Compatibility:__ WebKit 125.4: `Ajile.AddImportListener()`: Refactored to support callback function names by not using function expressions.
	+ __Improved:__ `Ajile.Unload()`: Fixed bug with unloading single-level namespaces.
	+ __Improved:__ `ImportAs()`: Fixed bug with not detecting a module/namespace assigned to a falsey value.
	+ __Improved:__ `ImportAs()`: Fixed bug with not sending notifications when importing something that was previously imported.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Fixed bug with not being able to remove multi-item listeners due to a mismatch between the external callback supplied and internal callback actually used.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Handles new notification object sent to listeners during notification.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Ensures cancellation of pending notifications by using notification thread ids stored via `Ajile.AddImportListener()`.
	+ __Improved:__ Fixed bug with detecting DOM Level 1 & 2 support.
	+ __Improved:__ Minor code cleanup: API compatibility comments, cloaking, generic listeners, version setting logic, importing, and notifications.
	+ __Improved: Docs: Ajile-Help.htm:__ Added GitHub Issues link and set Yahoo! Group as "(archive)".
	+ __Improved: Docs: Ajile-Overview.htm:__ Added link to license.
	+ __Improved: Docs: Ajile-Overview.htm:__ Rewrote Description and updated Features and Supported Versions section.
	+ __Improved: Docs: Ajile-License.htm:__ Added links to MPL and ajile.net.
	+ __Improved: Tests:__ Refactored test suite to use multi-item listener and new listener notification object.
	+ __Improved: Tests:__ Fixed bug that caused an error when trying to auto-switch from error to full results.
	+ __Improved: Tests:__ `Ajile`, `Import`, `ImportAs`, `Include`, `Namespace`: Updated messages to be simple and user-friendly; BDD-style.
	+ __Improved: Tests:__ `Ajile`, `Import`, `ImportAs`, `Include`, `Namespace`: Updated "is a method" tests to test for `Function` type.
	+ __Improved: Tests:__ `Ajile.AddImportListener()`: Rewrote tests to be more robust and jasmine-compliant.
	+ __Improved: Tests:__ Minor code cleanup.

***

+ 2013.02.06: [__ajile 1.7.3__](http://prdownloads.sourceforge.net/ajile/ajile.1.7.3.zip?download)
	+ __Improved:__ Initialization: Faster and simplified incompatibility detection.
	+ __Improved:__ Initialization: Simplified re-initialization detection.
	+ __Improved:__ Initialization: Removed unnecessary attempt to cloak __ajile__'s instance object.
	+ __Improved:__ Minor code cleanup.

***

+ 2013.02.05: [__ajile 1.6.8__](http://prdownloads.sourceforge.net/ajile/ajile.1.6.8.zip?download)
	+ __Improved: Compatibility:__ WebKit 125.4: Commented-out un-parsable callback function names.
	+ __Improved:__ Minor refactoring and cleanup of import listener removal and notification logic.

***

+ 2013.02.04: [__ajile 1.6.1__](http://prdownloads.sourceforge.net/ajile/ajile.1.6.1.zip?download)
	+ __New:__ Supports `Ajile.AddImportListener (["Module","globalProperty","namespaced.Module"], function(){});`.
	+ __New: Tests:__ `Ajile.AddImportListener (["Module","globalProperty","namespaced.Module"], function(){});`.
	+ __Improved:__ `Ajile.AddImportListener()`: All listeners now added before dispatching instant notifications.
	+ __Improved:__ `Ajile.AddImportListener()`: All notifications now sent asynchronously and tracked for canceling.
	+ __Improved:__ `Ajile.RemoveImportListener()`: Cancels all pending dispatched notifications.
	+ __Improved: Tests:__ `Ajile.AddImportListener()`: All tests moved out of __net...Ajile__ suite into new __net...Ajile.AddImportListener__ test suite module.
	+ __Improved: Tests:__ Fixed `Ajile.AddImportListener ("something.existing", function...); Import ("something.existing");` test.
	+ __Improved: Build: build/stage:__ Created to store staging resources.
	+ __Improved: Build: build.sh:__ Updated to use resources in __/build/stage__ plus minor cleanup.
	+ __Improved: Build:__ Removed unused build tools (crunchinator, packer, and custom_rhino.jar).
	+ __Improved:__ Default module path set to __/use/__ for environments unable to auto-detect __ajile__'s path.
	+ __Improved:__ Added internal `isArray()` to help with Array detection, falls back to `Array.isArray()` where available.

***

+ 2013.02.01: [__ajile 1.5.5__](http://prdownloads.sourceforge.net/ajile/ajile.1.5.5.zip?download)
	+ __New: Tests:__ Added `Ajile.Unload()` test case to verify fix for __ajile__ 1.4.5's regression.
	+ __Improved:__ Fixed `Ajile.Unload()` regression caused by __ajile__ 1.4.5's new `global` reference.
	+ __Improved: Tests:__ Major code cleanup; clarified messages and reordered `Ajile.AddImportListener()` tests.
	+ __Improved:__ Minor cloaking code cleanup.

***

+ 2013.01.29: [__ajile 1.5.3__](https://github.com/iskitz/ajile/blob/bbaf722e39bd38502b7bfe8a506ecfe6bd3f5998/lib/ajile/com.iskitz.ajile.1.5.3.src.js)
	+ __Improved:__ Refactored cloaking to correctly decide when modules can and should be cloaked.
	+ __Improved:__ Enables automatic cloaking during __ajile__'s creation.
	+ __Improved:__ Disables automatic cloaking when __ajile__ is unloaded.

***

+ 2013.01.28: [__ajile 1.5.0__](https://github.com/iskitz/ajile/blob/ba9c248670b1744707ba94abe0dfc048de973a63/lib/ajile/com.iskitz.ajile.1.5.0.src.js)
	+ __Improved:__ Fixed bug where aggressive cloaking stopped modules from being evaluated.
	+ __Improved:__ Fixed bug that caused cloaking of JavaScript's core Object and Function types.
	+ __Improved:__ Fixed bug in detecting a namespace's load-time options.

***
+ 2013.01.27: [__ajile 1.4.5__](https://github.com/iskitz/ajile/blob/baec1715407e5140a4475eff3d27838f80da2db7/lib/ajile/com.iskitz.ajile.1.4.5.src.js)
	+ __New:__ [Ensures the execution order](https://developer.mozilla.org/en-US/docs/HTML/Element/script#Attributes) of loaded and imported scripts in modern browsers via `script.async=false`.
	+ __Improved:__ Fixed bug that skipped notifying internal import listeners.
	+ __Improved:__ __Compatibility:__ WebWorkers and nodeJS: Removed [unnecessary `window` reference](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers) from all `window.clear*` and `window.set*` timer statements.
	+ __Improved:__ __Compatibility:__ WebKit 125.4: Commented-out un-parsable callback function names.
	+ __Improved:__ Added a "global" scope reference to __ajile__'s closure.
	+ __Improved:__ Replaced all non-window-specific `window` references with the global reference.
	+ __Improved:__ Minor Code Cleanup: `Load()`

***
+ 2013.01.27: [__ajile 1.3.8__](https://github.com/iskitz/ajile/blob/9be2d49ba499561510baf603cd77ad178d55d429/lib/ajile/com.iskitz.ajile.1.3.8.src.js)
	+ __New:__ Supports `Ajile.AddImportListener ("<any-global-property-name>", ...);`.
 	+ __New:__ Supports `Ajile.AddImportListener ("ShortName", ...);`
	+ __Improved:__ Fixed bug that broke `Ajile.AddImportListener (function listener (moduleName){...});`.
	+ __Improved:__ [Faster and more stable import notifications.](https://github.com/iskitz/ajile/commit/837ea50f6a80e15c1c2ecc61632aaaa90a51034f)
	+ __Improved:__ Faster namespace-to-path resolution via 98% less comparisons on average, 30% less in worst case.
 	+ __Improved:__ `Import()`, `ImportAs()` and `Include()` looks for the module/namespace in memory before attempting to load its script.
	+ __Improved:__ `Import()`, `ImportAs()` and `Include()` used after `Ajile.Unload()` will re-load the module/namespace's script.
	+ __Improved:__ `Import()`, `ImportAs()` and `Include()` auto-resolves module and namespace paths using their namespace notation.
 	+ __Improved:__ Minor Code Cleanup: `Load()` and internal import methods.

***
+ 2007.12.30: [__ajile 1.2.1__](http://prdownloads.sourceforge.net/ajile/Ajile.1.2.1.zip?download)
	+ __New:__ iCab 3.0.3+, OmniWeb 5.6+, Opera 5+, and SeaMonkey 1.0+ support.
	+ __New:__ Firebug, YUI, & Mochikit log level (info, warn, error) support.
	+ __New:__ SyntaxHighlighter JScript Brush with on-demand loading.
	+ __New:__ Ajile's re-initialization is now auto-detected and handled.
	+ __New:__ Ajile's version preserved even when removed from file name.
	+ __New:__ Global `undefined` for pre-JavaScript 1.3 browsers.
	+ __Improved:__ Fixed script double-loading bug seen in IE browsers.
	+ __Improved:__ Fixed log output corruption bug.
	+ __Improved:__ IE detection using JScript conditional compilation.
	+ __Improved:__ Ajile's runtime instance is now a light object literal.
	+ __Improved:__ Ajile's runtime source is now DOM invisible.
	+ __Improved:__ Faster & more efficient directive fail-safes.
	+ __Improved:__ More robust `Import` & `Include` listener notification.
	+ __Improved:__ More robust & efficient `Ajile.ShowLog()`.
	+ __Improved:__ Performance boost via fail-fasts, variable caching, & less strings.
	+ __Improved:__ Updated Examples page content, layout & keyboard navigation.

***
+ 2007.12.25: [__ajile 1.1.5__](http://prdownloads.sourceforge.net/ajile/Ajile.1.1.5.zip?download)
	+ __New:__ Supports iCab via `Load()` with `document.write()`.
	+ __Improved:__ __ajile__'s definition closure is now a self-executing function.
	+ __Improved:__ __ajile__'s version is available as a parameter to its self-executing closure.
	+ __Improved:__ __ajile__'s version is set to the closure's parameter when not detectable or available.
	+ __Improved:__ __ajile__'s version added its attribution message.
	+ __Improved:__ Early __ajile__ initialization and/or incompatibility detection and avoid's re-initialization unless overriding is enabled.
	+ __Improved:__ Attempts to cloak __ajile__'s instance during initialization.
	+ __Improved:__ Detects Internet Explorer using conditional compilation comment.
	+ __Improved:__ Fixed Internet Explorer & WebKit double-load bug.
	+ __Improved:__ `Load()`: Better script container detection.
	+ __Improved:__ `SetLegacy()`: Ensures that __Ajile__ is an object.
	+ __Improved:__ Logging: Fixed regular expression used to detect calling functions' names.
	+ __Improved:__ Logging: Enabled levels (i.e error, info, warn).
	+ __Improved:__ Adds `undefined` property to global scope for pre-ECMAScript 3 environments.
	+ __Improved:__ Replaced all `null` comparisons and default values with `undefined`.
	+ __Improved:__ Minor whitespace code cleanup and refactoring of internal `SimpleSet` type.

***
+ 2007.10.05: [__ajile 0.9.9.2__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.9.2.zip?download)
	+ __Improved:__ Fixed Internet Explorer support via refactored `Ajile.Unload()`.
	+ __Improved:__ Fixed logging typo caused by __ajile__ 0.9.9's refactoring.
	+ __Improved:__ Safari support of Examples page via `Namespace` in SyntaxHighlighter.

***
+ 2007.09.28: [__ajile 0.9.9.1__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.9.1.zip?download)
	+ __Improved:__ Fixed MVC bug observed when "." is in a page's query string.
	+ __Improved:__ Fixed minor regression caused by __ajile__ 0.9.9's refactoring.
	+ __Improved:__ Code cleanup on Examples page.
	+ __Improved:__ Fixed errors in Directives & Options API documentation.

***
+ 2007.09.16: [__ajile 0.9.9__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.9.zip?download)
	+ __Improved:__ Faster `Import` via code refactoring.
	+ __Improved:__ Fixed bug with versioned Imports and Includes.
	+ __Improved:__ Fixed bug with wildcard Includes.
	+ __Improved:__ Code cleanup and refactoring for improved performance.
	+ __Improved:__ Fixed debug log/Firebug compatibility issue.
	+ __Improved:__ Fixed Directives API documentation typos

***
+ 2007.09.04: [__ajile 0.9.8__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.8.zip?download)
	+ __New:__ Now supports Mozilla 0.9.1+ browsers.
	+ __New:__ Cloaking now supported in IE 5.01+.
	+ __New:__ Now uses YUI Compressor for code compression (~25K).
	+ __New:__ Examples page now use SyntaxHighlighter 1.5.1 for code highlighting.
	+ __Improved:__ `Ajile.Unload()` now unloads empty `com.iskitz.ajile` namespace.
	+ __Improved:__ `Ajile.Unload()` now unloads all legacy directives.
	+ __Improved:__ Updated `Ajile.Unload()` description in API docs.
	+ __Improved:__ Naming conflict warning provides more alternatives.
	+ __Improved:__ Code cleanup and refactoring for better cross-browser support.
	+ __Improved:__ Examples page clean-up and `LoadExample` correction.
	+ __Improved:__ Restored Examples page support for Blazer 3.0 on Treo 600.
	+ __Improved:__ Fixed month error in debug log's date-time stamp.

***
+ 2007.07.30: [__ajile 0.9.5__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.5.zip?download)
	+ __New:__ `Include` directive for importing without short-name access.
	+ __New:__ Now supports Camino 1.0+ browsers.
	+ __Improved:__ Cloaking now degrades gracefully for older browsers.
	+ __Improved:__ Cleaner log output with shorter timestamp & better grouping.
	+ __Improved:__ Added protection for improper instantiation of custom data types.
	+ __Improved:__ Better support for older browsers.
	+ __Improved:__ General code cleanup.

***
+ 2007.07.24: [__ajile 0.9__](http://prdownloads.sourceforge.net/ajile/Ajile.0.9.zip?download)
	+ __New:__ Supports all Firefox, Internet Explorer 4.01+, and Netscape 6.0.1+ browsers.
	+ __New:__ `Ajile.Unload([ns|module])` for namespace & module unloading.
	+ __New:__ Now uses jsUnit as testing framework.
	+ __New:__ Debug log integration with Firebug, MochiKit, & YUI loggers.
	+ __Improved:__ Full API backwards compatibility to __JSPackaging 1.0__ using `legacy` option.
	+ __Improved:__ Stronger defense against external `Object.prototype` changes.
	+ __Improved:__ Simplified examples & updated Examples page with unobtrusive scripting.
	+ __Improved:__ Compressed using custom_rhino.jar.
	+ __Improved:__ Discontinued packer use; broke working code & incompatible with IE 4 & 5

***
+ 2007.03.11: [__ajile 0.7.9__](http://prdownloads.sourceforge.net/ajile/Ajile.0.7.9.zip?download)
	+ __New:__ `legacy` load-time option to control backwards compatibility.
	+ __New:__ `Ajile.EnableLegacy()` to control backwards compatibility.
	+ __New:__ Legacy support is disabled by default.
	+ __New:__ Added documentation for all load-time options.
	+ __Improved:__ `Ajile.EnableOverride()` now works as intended.
	+ __Improved:__ Added packed version to download; used Dean Edward's Packer.
	+ __Improved:__ Removed documentation for deprecated features.

***
+ 2006.12.29: [__ajile 0.7.8__](http://prdownloads.sourceforge.net/ajile/Ajile.0.7.8.zip?download)
	+ __New:__ Safari supported added.
	+ __Improved:__ `Import` handling of circular references.

***
+ 2006.12.16: [__ajile 0.7.5__](http://prdownloads.sourceforge.net/ajile/Ajile.0.7.5.zip?download)
	+ __New:__ Active defense against external Object.prototype changes.
	+ __Improved:__ Treo 600 Blazer 3.0 browser support restored.
	+ __Improved:__ `Import` behavior stabilized for supported browsers.
	+ __Improved:__ `Import` more reliable for slow connections.
	+ __Improved:__ `Import("some.namespace.*")` leakage stopped.
	+ __Improved:__ More accurate `Import` & `Load` event logging.
	+ __Improved:__ General code cleanup & other minor fixes.

***
+ 2006.09.28: [__ajile 0.7__](http://prdownloads.sourceforge.net/ajile/Ajile.0.7.zip?download)
	+ __New:__ `refresh` load-time option to manipulate script caching.
	+ __New:__ `Ajile.EnableRefresh()` to manipulate script caching.
	+ __Improved:__ More efficient & reliable `Import` for supported browsers.
	+ __Improved:__ More compatible cloaking for varied `Import` scenarios.
	+ __Improved:__ More accurate and informative debug logging.
	+ __Improved:__ Logging of `Import` listener notifications.
	+ __Improved:__ Logging of `Namespace` load-time options.
	+ __Improved:__ Removed status bar message.
	+ __Improved:__ General code cleanup and other minor fixes.

***
+ 2006.09.11: [__ajile 0.6.5__](http://prdownloads.sourceforge.net/ajile/Ajile.0.6.5.zip?download)
	+ __New:__ `mvcshare` load-time option to manipulate shared auto-loader.
	+ __New:__ Simultaneous per-page & shared auto-loader use by default.
	+ __Improved:__ MVC: Reintroduced __ajile__ 0.5.5's shared auto-loader.
	+ __Improved:__ MVC: Fixed dot-delimited per-page auto-loader loading.
	+ __Improved:__ Import listeners only notify after dependency validation.
	+ __Improved:__ General code cleanup and other minor fixes.

***
+ 2006.08.02: [__ajile 0.6.2__](http://prdownloads.sourceforge.net/ajile/Ajile.0.6.2.zip?download)
	+ __New:__ Versioned Imports.
	+ __New:__ Configurable name conflict handling.
	+ __New:__ Configurable runtime source code cloaking.
	+ __New:__ Load-time option setting (set options in Ajile's src tag).
	+ __New:__ `Import` event notification.
	+ __New:__ Version detection from filename.
	+ __Improved:__ MVC support with per-page auto-loaders that replace version 0.5.5's shared auto-loader (i.e. for MyPage.htm auto-load MyPage.js).
	+ __Improved:__ Support wildcard imports for single file namespaces.
	+ __Improved:__ Programmatic option setting.
	+ __Improved:__ Greater packaging flexibility (not just '.' or '/')
	+ __Improved:__ More informative debug log output.
	+ __Improved:__ Faster `Import` path resolution.

***
+ 2006.07.11: [__ajile 0.5.5__](http://prdownloads.sourceforge.net/ajile/Ajile.0.5.5.zip?download)
	+ __Improved:__ Restored browser support for Blazer 3.0 on Treo 600.
	+ __Improved:__ Fixed wild-card imports: `Import("com.mydomain.*");`
	+ __Improved:__ More user-friendly debug log viewing via `Ajile.ShowLog()`.
	+ __Improved:__ Better runtime source code cloaking.
	+ __Improved:__ Modified Load to circumvent MSIE 6 DOM incompatibility.
	+ __Improved:__ Removed enhanced `window.alert()` due to MSIE 6 DOM conflicts.

***
+ 2006.06.08: [__ajile 0.5__](http://prdownloads.sourceforge.net/ajile/Ajile.0.5.zip?download)
	+ __New:__ Now supports Opera 7.54+.
	+ __New:__ Automatic runtime source code cloaking.
	+ __New:__ Simplified use via shared auto-loader (index.js).
		+ Simplifies use by making the `com.iskitz.ajile.<version>.js` script file the only one that needs to be specified in the web page. All other script/module dependencies can be defined within the file without modifying the web page, great for MVC implementations!.
	+ __New:__ Debug log viewing via `Ajile.ShowLog()` function.
	+ __New:__ Memory management via `Ajile.Unload()` function.
	+ __New:__ HTML DOM Insertion of inline JavaScript.
	+ __Improved:__ Faster importing with no `window.onload` dependency.
	+ __Improved:__ Debug logging via enhanced `window.alert()` function.
	+ __Improved:__ Renamed `Ajile.DOT_NAMESPACE` property to `Ajile.USE_NAME`.
	+ __Improved:__ Renamed `Ajile.DIR_NAMESPACE` property to `Ajile.USE_PATH`.
	+ __Improved:__ Backwards compatibility for renamed properties.

***
+ 2006.01.22: [__ajile 0.4__](http://prdownloads.sourceforge.net/ajile/Ajile.0.4.zip?download)
	+ __New: API:__ `ImportAs` directive:
		+ `ImportAs ("MyAlias", "com.yoursite.SpecialType");`
		+ Increases the developer's ability to control imported types or objects and is an excellent means for handling type ambiguities.
	+ __New: API:__ Renamed `Package` directive to `Namespace`.
	+ __New: API:__ Renamed `PackageException` to `NamespaceException`.
	+ __New:__ Ambiguity example showcasing `ImportAs`.
	+ __Improved:__ Backwards compatibility for `Package` and `PackageException`.
	+ __Improved:__ Better auto-detection of script path and packaging style.
	+ __Improved:__ Better resource cleanup when unloaded.

***
+ 2005.11.01: [__ajile 0.3.7__](http://prdownloads.sourceforge.net/ajile/Ajile.0.3.7.zip?download)
	+ __New: API:__ `com.iskitz.ajile` is __ajile__'s new namespace.
	+ __Improved:__ Fixed bug with automatic path detection for imports.
	+ __Improved:__ Single module for DOM 2 EventTarget emulation.
	+ __Improved:__ Compressed __ajile__ and DOM 2 EventTarget modules.
		+ __ajile__ and the DOM 2 EventTarget modules are now 50% smaller. The reduced footprint results in significantly faster load times when used in the Internet environment.
	+ __Improved:__ General cleanup (dead code removal, etc.).

***
+ 2005.09.30: [__ajile 0.3.6b__](http://prdownloads.sourceforge.net/ajile/Ajile.0.3.6b.zip?download)
	+ __New:__ Renamed [__JSPackaging__](http://sourceforge.net/projects/jspackaging/) to [__ajile__](http://ajile.net/), a play on the word agile, meaning fast, light and nimble.
	+ __New:__ Supports Microsoft Internet Explorer 6+, Mozilla FireFox 1.0+, Blazer 3.0 on Treo 600, requires JavaScript 1.4+, ECMA-262, Edition 3+, or JScript 5.0.
	+ __New: API:__ `com.iskitz.js.ajile` is __ajile__'s new namespace.
	+ __New: API:__ `JSImport()` is now `Import()`.
	+ __New: API:__ `JSLoad()` is now `Load()`.
	+ __New: API:__ `JSPackage()` is now `Package()`.
	+ __New: API:__ `JSPackageException()` is now `PackageException()`.
	+ __New: API:__ `JSPackaging.CompleteImports()` has been removed.
	+ __New: API:__ `JSPackaging.JSPacked()` has been removed.
	+ __New: API:__ `JSPackaging.SetBasePath()` has been removed.
	+ __New: API:__ `Ajile.DIR_NAMESPACE` for specifying folder-style packaging when using `Import()`.
	+ __New: API:__ `Ajile.DOT_NAMESPACE` for specifying dot-delimited file-style packaging when using `Import()`.
	+ __New: API:__ `Ajile.EnableDebugging ([boolean])` toggles on/off __ajile__'s logging to the window's status bar.
	+ __New: API:__ `Ajile.GetVersion()` returns __ajile__'s version.
	+ __New: API:__ `Import()` allows using wildcards (i.e. `Import ("com.iskitz.js.examples.*");`).
	+ __New: API:__ `Package()` allows specifying a default path and packaging style to be used for loading all scripts within that package.
	+ __New:__ Adds `window.addEventListener()` functionality in environments [IE] where that API is unsupported via custom DOM 2 EventTarget modules.
	+ __New:__ Automatically detects and uses __ajile__'s own path as the base path from which to load imported scripts. If that detection fails it uses the location of the first import.
	+ __New:__ Automatically detects and uses __ajile__'s packaging style as the default for imports. If that detection fails, it defaults to dot-delimited file style packaging.
	+ __New:__ Logs information about various steps to the window's status bar if debugging is enabled.
	+ __New:__ Ensures that loaded script's language property is always set, default is `JavaScript`.
	+ __Improved:__ Uses window's `onload` event to complete pending imports, no longer using timer to poll.
	+ __Improved:__ Uses window's `onerror` event to suppress [IE's] javascript error popup dialogs.
	+ __Improved:__ Uses window's `onunload` event to unload __ajile__ from the window's context and remove `window.addEventListener` augmentation.
	+ __Improved:__ Aborts initialization if the environment's DOM doesn't support dynamic script element insertion (i.e. `document.createElement ("script");`).
	+ __Improved:__ Cache's the document's `HEAD` to avoid re-querying the DOM for it on every `Load()` and `Import()`.
	+ __Improved:__ `Load()` uses `document.write` in environments that don't support DOM script insertion (i.e. Blazer 3.0 on Treo 600).
	+ __Improved:__ `Import()` protects against overriding core DOM types (e.g. `Node`, `NodeList`, `MouseEvent`).

***
+ 2004.05.05: [__JSPackaging 2.1__](http://prdownloads.sourceforge.net/ajile/JSPackaging.2.1.zip?download)
	+ __New: API:__ `com.iskitz.js.packaging` is __JSPackaging__'s new namespace.
	+ __New: API:__ `JSBasePath()` is now `JSPackaging.SetBasePath()`.
	+ __New: API:__ [`JSPackaging.CompleteImports()`](https://github.com/iskitz/ajile/blob/public/use/com.iskitz.js.packaging.js#L110) is now public; moved from within  `JSImport()`.
	+ __New: API:__ `__JSBasePath` has been removed.
	+ __New: API:__ `__JSPacked` has been removed.
	+ __New:__ Encapsulated all of __JSPackaging__ within its [object-based namespace](https://github.com/iskitz/ajile/blob/public/use/com.iskitz.js.packaging.js#L62) [singleton](https://en.wikipedia.org/wiki/Singleton_pattern).
	+ __Improved:__ Encapsulated API publishing [within an internal method](https://github.com/iskitz/ajile/blob/public/use/com.iskitz.js.packaging.js#L134).
	+ __Improved:__ Added argument API documentation for `JSImport()`, `JSLoad()`, and `JSPackage()`.
	+ __Improved:__ Renamed many internal variables to improve code legibility and comprehension.

***
+ 2004.02.08: [__JSPackaging 2.0__](http://prdownloads.sourceforge.net/ajile/JSPackaging.2.0.zip?download)
	+ __New: API:__ `com.iskitz.jspackaging` is __JSPackaging__'s new namespace.
	+ __New: API:__ `com.iskitz.jspackaging.jsBasePath` preserves __JSPackaging's__ load-time location.
	+ __New: API:__ `JSBasePath()`: Sets the default location from which to load external scripts.
	+ __New: API:__ `__JSBasePath`: Saves the default location from which to load external scripts.
	+ __New: API:__ `JSPacked()`: Specifies use of filename-packed vs. directory-expanded (default) packaging.
	+ __New: API:__ `__JSPacked`: Remembers use of filename-packed vs. directory-expanded (default) packaging.
	+ __New: API:__ `JSImport()`: Added `packed` argument to support filename-packaging.
	+ __Improved:__ `JSImport()`: No longer uses `eval()` to create namespaced modules.
	+ __Improved:__ Suppresses error popup windows for less disruptive user experience.
	+ ...

***
+ 2003.11.19: [__JSPackaging 1.0__](http://prdownloads.sourceforge.net/ajile/JSPackaging.1.0.zip?download)
	+ [Michael Lee (iskitz)](https://github.com/iskitz) created [__JSPackaging__](http://sourceforge.net/projects/jspackaging/) to bring simple programatic script loading to JavaScript and to eliminate global scope name conflicts that can quickly, quietly, and easily happen when including multiple script files or snippets within a single HTML document. __JSPackaging__ achieves this by providing an API for:
		+ Defining namespaces to encapsulate data and functionality,
		+ Defining script dependencies, and
		+ Simplifying external script loading via:
			+ HTML DOM Insertion of local JavaScript files.
			+ HTML DOM Insertion of remote JavaScript files without [Same-origin policy](https://en.wikipedia.org/wiki/Same-origin_policy) restrictions.