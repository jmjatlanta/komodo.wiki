To help with locking we can do static code analysis and/or runtime checks. 

To enable runtime checks, compile with clang or gcc, using the command line parameter -DDEBUG_LOCKORDER.

To compile with clang, modify the linux.mk file and replace gcc with clang. Also replace g++ with clang++.

To enable static code analysis, compile with clang, using the command line parameter -Wthread-safety Note that the file threadsafety.h contains the macros used by the clang compiler to do the static analysis. Details can be found [here](http://clang.llvm.org/docs/LanguageExtensions.html#threadsafety).

