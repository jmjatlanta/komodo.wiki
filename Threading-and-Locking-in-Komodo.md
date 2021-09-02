To help with locking we can do static code analysis and/or runtime checks.

To enable static code analysis, compile with clang, using the command line parameter -Wthread-safety

To compile with clang, modify the linux.mk file and replace gcc with clang. Also replace g++ with clang++.

To enable runtime checks, compile with clang or gcc, using the command line parameter -DDEBUG_LOCKORDER