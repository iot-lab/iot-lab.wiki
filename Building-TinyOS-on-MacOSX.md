Building TinyOS on MacOS X Mountain Lion 10.8 runs fine on the latest OS X Mountain Lion 10.8.3.
There a few catches though:

*    msp430-gcc builds fine, you will find many how-tos online gcc version 4.6.3 20120301 (mspgcc LTS 20120406 unpatched) http://sourceforge.net/projects/mspgcc/
*    nesc has to be built using a genuine gcc (if compiled with OS X compilers it will produce a binary that cannot compile any code, even with llvm-gcc), recommended option is using Hombrew to install the latest gcc 4.7 (brew install gcc)
*    TinyOS tools need Java and you need to modify tools/tinyos/misc/tos-locate-jre to find your vitrual machine (xcode_jdk=/System/Library/Frameworks/JavaVM.framework/Headers works fine for me but it depends on your Java install Apple vs. Oracle, etc.)
*    also add $(EXEEXT) to some of the targets in tools/tinyos/java/env/Makefile.am and tools/tinyos/java/serial/Makefile.am for the build to stop complaining (not needed any more on the latest versions)

