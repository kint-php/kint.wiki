### v.01 (2011-01-24)
  * Public release.

### v.02 (2011-01-26)
  * Lots of interface improvements, mouse navigation additions.
  * Javascript and css minified for the downloaded version.
  * Configuration changed from a class with static variables to a global array to allow expressions in configuration values. The array is uniquely named and unset upon first initialization of the class.

### v.03 (2011-02-07)
  * Made jquery use compatibility mode http://code.google.com/p/kint/issues/detail?id=3
  * Wrong case in callback parameter http://code.google.com/p/kint/issues/detail?id=1
  * Made it so Kint::trace() optionally accepts a trace to be output (for example from an exception `$e->getTrace()`)

### v.12 (2011-03-24)
  * Rewrote the javascript code to not require jQuery so it's no longer included in the output (~60k of code saved).
  * As a result, the JS will only work on the latest browsers (IE9, Firefox3, Chrome). Who develops on an older browser anyway :)
  * _Lots_ of small fixes here and there.
  * Changed the case of the class file http://code.google.com/p/kint/issues/detail?id=2

### v.24 (2011-12-29)
  * note, the huge time gap is due to v.20 was released as a beta months ago;
  * fixed issues (mostly feature requests) from the <a href="http://code.google.com/p/kint/issues/list?can=1">issue tracker</a> - up to, and including, #15;
  * implemented color coding to easily see dumps that are called from loops;
  * reorganized file structure;
  * added object output in trace. If a dynamic method was called, click on `ClassName->methodName` to see the object output;
  * `s()` and `sd()` rewritten to be much more informative, they now output the same info as the full-featured `Kint::dump()` - except the callee line;

### v.26 (2011-12-29)
  * now dumped objects display the static values of their parent class - both public and private/protected
  * fixed recursive array display

### v.31
  * fixed <a href="http://code.google.com/p/kint/issues/list?can=1&q=">issues</a> #17, #18, #20, #21, #22
  * doubleclick on minus icon in kint output collapses all
  * minor bugs and style inconsistencies

### v.32
  * bugfix


### v1.0 (2012-05-17)
  * Refactored most of the code from scratch.
  * Tabular data is now optionally showed in a table layout.
  * Custom data parsers are supported, JSON and SplFileInfo are included in this version, more will follow.
  * When dumping `get_defined_vars()` results are displayed as separate variables, which they are, not an array. Same functionality can be achieved if dumping a variable named `$_kint_flatten`.
  * `s()` and `sd()` is now also a wrapper to `Kint::dump()` so can use the modifiers and other advanced features.
  * Migrated to gitHub