## Operating System Support
* We provide *limited* support to OS releases that hasn't EOL'd, issues about EOL'd system compatibility may be triaged as wont-fix

## GNU Bash
WoeUSB exploits several relatively-recent features from GNU Bash interpreters scripting language, unfortunately this is a trade-off of code maintainability and backward compatibility.  Due to the relatively easiness of building and installing a modern GNU Bash interpreter these compatibility issues might be classified as wont-fix.  The following is the currently-known recent features that require interpreter support and their details:

### Arrays
Yep arrays parameter type is used in WoeUSB, so Bash <V4 probably isn't compatible with WoeUSB.

### Namerefs
Namerefs are used to limit use of the global variables, it requires Bash 4.4
