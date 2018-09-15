## Operating System Distribution Support
We provide *limited* support to OS releases that hasn't EOL'd, issues about EOL'd systems' compatibility may be triaged as wont-fix

* [Releases - Ubuntu Wiki](https://wiki.ubuntu.com/Releases)

## GNU Bash
WoeUSB uses several relatively-recent features from GNU Bash interpreters scripting language, this is a trade-off of code maintainability and backward compatibility and unfortunately will affect users that use a slow-paced distribution.  Due to the relative easiness of building and installing a modern GNU Bash interpreter these compatibility issues might be classified as wont-fix.  The following is the currently-known [recent features](http://mywiki.wooledge.org/BashFAQ/061) that require interpreter support and their details:

### Arrays
Requires Bash >V2

### Associative Arrays
* Introduced in Bash 4.0
* `test -v 'array[element]'` (bug fix) introduced in **Bash 4.3**.

### Indirections (Namerefs)
* Indirections (Namerefs) are used to limit the use of the global variables, it requires **Bash 4.3**
* `declare/typeset -n` and associated changes to `${!ref}` and `for..in` requires **Bash 4.3**

## External Commands Call
### Long Option Names
We use the long version of command-line options in our command call by default due to improving code readability, however, older version of the utility may not implement them yet.

```sh
rm\
    --recursive
    unneeded-stuffs/
```

If such cases occur on a distribution that hasn't EoL'd, changes will be made to use their short variant to maintain compatibility, please file an issue on the issue tracker.