Welcome to the script-plugin wiki!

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