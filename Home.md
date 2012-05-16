# Kint - debugging helper for PHP developers

Kint for PHP is a _zero-setup_ tool to output information about variables and stack traces prettily and comfortably. Extremely easy to use but powerful and customizable.

Kint is an ideological successor _(and a superior alternative)_ to Krumo, which you may know as "Var_dump 2.0". Krumo, unfortunately, is long abandoned by the developer and I've found many issues with it in personal use.

Kint boasts a lot of new unique features over Krumo and similar tools and also bundles a full-featured backtrace output - the most efficient and comfortable to use out there.

----

## Installation

Simply place the `kint` directory anywhere comfy and include the `Kint.class.php` file
from there:

	<?php
	require '/kint/Kint.class.php';
	
	Kint::dump($_SERVER);

You can _optionally_ copy the included `config.default.php` and rename to `config.php` to override default values, but that's, again, entirely optional and you're fine without this step.

## Usage

### To dump a variable:

     Kint::dump($variable1,$variable2);
     // or simply
     d($variable1,$variable2); // shorthand alias of Kint::dump()


There is often a need to halt execution after dumping a particular variable:

    dd($variable); // execution will stop after this statement; same as d($variable);die;

To print out variable information in simple html-free, whitespace-formatted text:

    s($variable); // stands for "simple"
    // or, as before
    sd($variable); // this will halt execution after displaying data

You can also use modifiers; see examples below (note the trailing symbol):

    +d($variable);
    -Kint::dump($variable); // works on direct and shorthand calls
    @d($variable);

  * **+** will output bypassing the nesting depth limit of the variable (useful for outputting very complex objects, be warned, it may cause your browser to hang in extreme cases);
  * **-** will run <a href="http://php.net/manual/en/function.ob-clean.php">ob_clean()</a> beforehand, so this dump is (most of the time) shown at the top of the page - instead of being wrapped in HTML that was already outputted. Best used with `dd()`;
  * **@** will return the output of the `Kint::dump()` instead of displaying it on screen;


Note, these are possible because _the class analyzes the PHP code itself 
where it was called from_.

### To display backtrace

    Kint::trace();

The displayed information for each step of the trace includes the source snippet, passed arguments and the object at the time of calling. Optionally accepts an array to output as trace.

### Mouse navigation
  * Variable nodes and trace elements are expanded on click. 
  * A click on the `[+]` icon will expand the clicked node and all of its children.
  * Double-clicking any `[+]` toggles expansion of _all_ nodes on the page.
  * A single click on a variable or key _name_ will auto-select it for easy copying.
  * When viewing trace, clicking the `[+]` will show source snippet where code took place, clicking on the `Class->method()` will display the object on which it was called (only applicable for dynamic method calls, obviously), and clicking on `arguments` will show passed arguments.

## Configuration
You can _optionally_ copy the included `config.default.php` and rename to `config.php` to override default values, but that's, again, entirely optional and you're fine without this step. All configuration parameters are explained in depth in the config file.

To configure _phpStorm_ to make the place of code where kint was called from clickable, see [here](https://github.com/raveren/kint/wiki/Configuring-phpStorm-to-jump-to-callee-line).


## Notes

This tool is used heavily in real life development by the developer and constantly improved, just not committed as often. Issues and feature requests are [very welcome](https://github.com/raveren/kint/issues) and will be fixed/implemented as soon as possible.

Avoid using this tool in non-development servers, I cannot be held responsible for the performance, security and stability issues Kint may cause.


## Version history

For full changelog [see here](https://github.com/raveren/kint/wiki/Changelog).

### To do

  * Add more advanced loop detection
  * Add some basic benchmarking features;
  * Implement better support for skins;
  * Implement a keyboard interface (ideas are VERY welcome);
  * Add more modifiers, ability to combine them;

***

### Author 
**Rokas Šleinius** (<a href="http://careers.stackoverflow.com/rokas-sleinius" title="Rokas Šleinius CV">CV</a>) 

![](http://img199.yfrog.com/img199/4323/imageda.png)

***

Design by **Mindaugas Stankaitis**