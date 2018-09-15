## Operating System Distribution Support
We provide *limited* support to OS releases that hasn't EOL'd, issues about EOL'd systems' compatibility may be triaged as wont-fix

* [Releases - Ubuntu Wiki](https://wiki.ubuntu.com/Releases)

## GNU Bash
WoeUSB uses several relatively-recent features from GNU Bash interpreters scripting language, this is a trade-off of code maintainability and backward compatibility and unfortunately will affect users that uses a slow-paced distribution.  Due to the relatively easiness of building and installing a modern GNU Bash interpreter these compatibility issues might be classified as wont-fix.  The following is the currently-known [recent features](http://mywiki.wooledge.org/BashFAQ/061) that require interpreter support and their details:

### Arrays
Requires Bash >V2

### Indirections (Namerefs)
Indirections (Namerefs) are used to limit use of the global variables, it requires Bash 4.3

## External Commands Call
### Long Option Names
We uses the long version of command-line options in our command call by default due to improve code readability, however older version of the utility may not implement them yet.

```sh
rm\
    --recursive
    unneeded-stuffs/
```

If such cases occur on a distribution that hasn't EoL'd, changes will be made to use their short variant to maintain compatibility, please file an issue on the issue tracker.