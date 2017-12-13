Principles of the Script-Plugin:
* Bring DrRacket closer to Emacs---empower the DrRacket user.
* Make it easy to modify and extend DrRacket.
* Writing a very simple script should be very simple and quick.
* No need to restart DrRacket after writing a new script or modifying an existing one.

List of ideas for the (maybe) next version of the script-plugin, so that it has a chance to be included in the main distribution:
* rename the 'examples' directory to 'scripts'.
* Probably no name is required if included in DrRacket. 'scripts' is probably fine. 
* Add the possibility for /temporary/ scripts, that are even more easy to write, and get rid of, like an additional panel to parse the current file (not sure yet for what purpose though, maybe ).
* No rktd file? Maybe using submodules to have everything in the same page
* Think harder about how to make sure user defined scripts are untouched when new version of the plugin are available, but allow for modifying bundled scripts easily, possibly reverting to their bundled version. Possibility: Import/copy bundled script, plus Revert to bundled script (delete local copy).


Questions  (noting not all are sensible and some conflict with each other)
* Should all scripts be in one file like Emacs config?
* What should be the relationship be to the existing 'Add user defined keybindings'?
* Identity
  * Should it have an nice icon? - a nice signals 'new' functionality 
  * Would be nice to give it a name as it can be switched on or off - 'scripts' seem to generic but this is exciting
* could 'examples' be named to something more descriptive than 'scripts'?
  * how about 'script-library'? other suggestions: ‘bundled-scripts’, ‘master-copies’ or ‘original-scripts’ as the scripts in the examples directory are not runabout copied to the users scripts folder
* if you have a 'script-library' that implies being able to select the ones you want
  * e.g. 'tweet selection' is a powerful example, but you probably don't want it loaded as default.
* Does 'Add user defined keybindings' do anything that script-plugin can't?
* Should 'Manage scripts' be like the preference dialog? 
  * Should it be part of the preferences dialog? (that generates .rktd files?)
  * should it have its own editor?
  * should it be _replace_ to 'Add user defined keybindings' and 'add user defined keybindings from PLaneT'
* Should there be a #lang racket/script that imports some suitable default requires, and has macros that;
  a. lets you define configuration and scripts in the one file 
     * new define construct `(define/script (identifier "label" args) (/additional parameters?/) ...)`
  b. ??
* exporting script to GitHub/Gist/Pasterack?
* Should scripts have their own package-catalog?
* .rktd as a `#lang` like `#lang info`?
* importing scripts from scripts /package-catalog/
* should scripts _always_ appear in a menu as a menu item?
* add a list of scripts and supplied identifiers 
* warn if redefining an existing script identifier
