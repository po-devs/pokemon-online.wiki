# Script Environment

The script will execute in a global environment, and the return value of the initial execution is the ```script``` object.


Some non-standard extensions to javascript are present. If you receive an error, you can get a backtrace using <error>.backtracetext. This is assigned when the exception is _thrown_ and it is a string separated with newlines '\n'.

Some functions are old and deprecated, they are not recommended for use but are listed here:


## [Script Functions](https://github.com/po-devs/pokemon-online/wiki/Server-Script-Functions)

The script functions are properties of the sys object (with one or two exceptions) and they allow you to interface with the C++ code in a safe way.
