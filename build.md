OsFive uses GNU make-based build mechanism.

The master makefile has to be located in your app directory and named Makefile or GNUmakefile. This makefile has to include osfive internal set of makefiles that describe building rules, library and kernel files loading, toolchain to use, etc. The entire set is loaded by "default.mk".

Build system is not recursive, so make is called only once to build entire application.

Variables that must be defined in the master Makefile are:
#### APP
  Your app name.

#### MACHINE
  The machine you target. OsFive supports three machines: arm, mips and riscv.

#### OBJECTS
  The list of object files of your application. Note the extension of these files is ".o" for both C and Assembler files. The path of entries must be relative to your application directory.

#### LDSCRIPT
  An ldscript that will be passed to linker to link your application.

#### KERNEL
  A set of kernel options. Based on this some files will be included and some not included to the build. All available options you can find in sys/conf/files.

#### LIBRARIES
  Indicate which libraries to include to the build. A small set of libraries included to OsFive and can be found in lib/.

#### CFLAGS
  A C compiler flags that will be passed to compiler.

### Example

`APP = stm32l4-test`
`MACHINE = arm`

`LDSCRIPT = ${CURDIR}/ldscript`

`OBJECTS = main.o test.o`

`KERNEL = malloc sched`
`LIBRARIES = libc`

`CFLAGS = -mcpu=cortex-m4 -g -nostdlib -nostdinc`