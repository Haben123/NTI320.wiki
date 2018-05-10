What is the difference between bello, pello, and cello?
Bello, is the hello world program output of a bash code, Pello is the hello world output of a python code and Cello is the hello world output of C program.
 

What is source code?
Source code is human-readable instructions to the computer, that describes how to perform a computation. also, Source code is expressed using a programming language.

 What is natively compiled code?  Interpreted code? Byte compiled code?

Natively compiled code is code written in the form of software which is written in a programming language that compiles to machine code, with a resulting binary executable file.

Interpreted code is code written that doesn't compile to machine code. Bash and Python are examples.
Byte compiled can be compiled into byte code and then executed by the language virtual machine. 

byte compiled code, is not humanly readable, and runs faster than humanly readable code. 

How do you make a software license?

Create a LICENSE file using the command: $ cat /tmp/LICENSE 

What is the purpose of each of the directories listed below:
BUILD: When packages are built, various %buildroot directories are created here. This is useful for investigating a failed build if the logs output do not provide enough information.

RPMS: Binary RPMs are created here, in subdirectories for different architectures.

SOURCES: Here, the packager puts compressed source code archives and patches. The rpmbuild command looks for them here.

SPECS: The packager puts SPEC files here.

SRPMS: When rpmbuild is used to build an SRPM instead of a binary RPM, the resulting SRPM is created here.