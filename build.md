OsFive uses GNU make-based build mechanism.

The master makefile has to be located in your app directory and named Makefile or GNUmakefile. This makefile has to include osfive internal set of makefiles that describe building rules, library and kernel files loading, toolchain to use, etc. The entire set is loaded by "default.mk".

Build system is not recursive, so make is called only once to build entire application.

Variables that must be defined in the master Makefile are:
### APP
  Your app name, for example stm32l4-test

#### MACHINE
  The machine you target. OsFive supports three machines: arm, mips and riscv.

* OBJECTS -- list of object files of your application. Note the extension of these files is ".o" for both C and Assembler files.
* LDSCRIPT -- an ldscript that will be passed to linker to link your application.
* KERNEL -- a set of kernel options. Based on this some files will be included to the build. All available options you can find in sys/conf/files.
* LIBRARIES -- indicate which libraries to include to the build.
* CFLAGS -- a C compiler flags that will be passed to compiler.