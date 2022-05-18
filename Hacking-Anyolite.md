If you are still not entirely happy with the scope of Anyolite, feel encouraged to add your own features to it. This page will give some details on the code structure and guidelines for the Anyolite code.

## Source files

* `BytecodeCompiler.cr` - A simple script-like file to compile Ruby files into bytecode files.
* `BytecodeGetter.cr` - A simple script-like file to compile Ruby files into bytecode arrays.
* `Macro.cr` - A file in which all macro files are required.
* `Main.cr` - The `Anyolite` module including all annotations and the most important classes and methods for regular use.
* `Preloader.cr` - Bytecode routines and macros.
* `RbArgCache.cr` - A singleton module for temporarily storing block arguments.
* `RbCast.cr` - Collection of methods for casting values between Ruby and Crystal.
* `RbClass.cr` - A wrapper for Ruby classes.
* `RbClassCache.cr` - Cache for wrapped classes and modules.
* `RbInternal.cr` - Loads implementation-dependent Ruby API methods.
* `RbInterpreter.cr` - A wrapper for the Ruby interpreter.
* `RbModule.cr` - A wrapper for Ruby modules.
* `RbRefTable.cr` - The reference table for the current interpreter and Crystal objects passed to Ruby.
* `RbTypeCache.cr` - Container of internal Ruby data structures and destructors.

## Structure