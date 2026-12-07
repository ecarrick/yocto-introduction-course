# Lesson 1 HW Notes

## Toolchain Used

(GNU Toolchain for the A-profile Architecture 9.2-2019.12 (arm-9.10)) 9.2.1 20191025
downloaded from
https://developer.arm.com/-/media/Files/downloads/gnu-a/9.2-2019.12/binrel/gcc-arm-9.2-2019.12-x86_64-aarch64-none-linux-gnu.tar.xz

## Build Commands

build for local, not cross compiled:

> make clean && make

build cross compile for AARCH64:

> make clean && make CROSS_COMPILE=aarch64-none-linux-gnu-

clean

> make clean

## Inline Questions
### 2. 
> Which compiler option produces position-independent code, and why is it used for shared-library objects?

The position independent code is produced with -fPIC. In short, a singular self contained program can have all fixed addresses. A shared library, by definition of being dynamic, means not all addresses are fixed. It instructs the compiler to avoid using fixed addresses for everything in the program.

### 3.

> Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

Because we could have compiled with a cross compiler that outputs a program meant to be run on a system with a different architecture. Reading the file meta data is the better way to verify a program is meant for your local system.

### 4.

> - Which `NEEDED` entry in `hello` records its dependency on your library?

this one:
>  0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]

> - Where is `print_message` undefined, and where is it defined?

It's undefined as symbol in the executable and defined in the shared library that's dynamically loaded.
You can see it undefined here when checking the dynamic symbols with readelf of `hello`:
```
Symbol table '.dynsym' contains 7 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterTMCloneTable
     2: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
     3: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND __libc_start_main@GLIBC_2.17 (2)
     4: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     5: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND abort@GLIBC_2.17 (2)
     6: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMCloneTable
```

and defined here in the shared library using the same tool.

```
Symbol table '.dynsym' contains 9 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000000000468     0 SECTION LOCAL  DEFAULT    9 
     2: 0000000000011018     0 SECTION LOCAL  DEFAULT   21 
     3: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_deregisterTMCloneTable
     4: 0000000000000000     0 FUNC    WEAK   DEFAULT  UND __cxa_finalize@GLIBC_2.17 (2)
     5: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND __gmon_start__
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
     7: 0000000000000000     0 NOTYPE  WEAK   DEFAULT  UND _ITM_registerTMCloneTable
     8: 00000000000005a4    32 FUNC    GLOBAL DEFAULT   11 print_message
```

> - Which library supplies the C output routine used by `message.c`?

The Shared library: libc.so.6 supplies the shared library for output. You can see it linked as `puts` in the dynamic symbols for the libmessage.so

```
     6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
```


> - How will the **runtime dynamic loader** find `libmessage.so` after the two files are copied to another machine?

The runtime dynamic loader checks the library rpath which I've supplied with $ORIGIN to identify the directory the executable currently exists.
I chose to utilize the $ORIGIN approach. I learned it was a placeholder the dynamic loader replaces with the executable's folder, stored in hello's RPATH. I thought it'd minimize extra commands when running and allow the program to be run regardless of folder as long as the library is in the same folder as hello. It felt like the cleanest end result.

## Interesting problems
My local network raspberry pi is running a relatively old version of raspberrypi Linux that only has GLIBC 2.31. I started with downloading the latest ARM toolchain which builds with GLIBC v2.42, but my local device couldn't execute it.

## Self verification
The commands requested are in `verification_commands.txt`. A local test including executing the program on an external system is available to view in `self_verification.log`