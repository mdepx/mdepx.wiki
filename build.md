Mdepx implements GNU make-based build mechanism.

The master makefile has to be located in your app directory and named Makefile or GNUmakefile. This makefile has to include mdepx internal set of makefiles that describe building rules, library and kernel files to load, toolchain to use, etc. The entire set is loaded by "default.mk".
Note that build system is not recursive, so make is called only once to build entire application.

Variables that must be defined in the master Makefile are:
#### APP
  Your app name. Example: stm32l4-test

#### MACHINE
  The machine you target. Mdepx supports three machines: arm, mips and riscv.

#### OBJECTS
  The list of object files of your application. Note the extension of these files is ".o" for both C and Assembler files. The path of entries must be relative to your application directory.

#### LDSCRIPT
  An ldscript that will be passed to linker to link your application.

#### KERNEL
  A set of kernel options. Based on this some files will be included and some not included to the build. All available options you can find in sys/conf/files.

#### LIBRARIES
  Indicate which libraries to include to the build. A small set of libraries included to Mdepx and can be found in lib/.

#### CFLAGS
  A C compiler flags that will be passed to compiler.

Note there are several variables used specially by GNU make, for example ${CURDIR}. More information you can find at [GNU Make Quick Reference](https://www.gnu.org/software/make/manual/html_node/Quick-Reference.html).

default.mk has to be included at the bottom of master Makefile.

#### Config