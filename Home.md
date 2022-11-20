Project Instructions:
(https://canvas.pitt.edu/courses/164786/files/11072185?module_item_id=3431643)

Overview:
Write a small framework to create communicating event loop systems in C.
The system should start a main event loop, which then may create more
event loops, which may communicate with one another through events. It
should be possible to finish event loops. Each event loop should run in its
own OS thread, which means that communication between event loops has
to be made thread-safe.

Notes:
You should write an example program example that uses your framework.
The interactive program should demonstrate a mix of IO and CPU bound
operations distributed over multiple event loops. The IO may be via stdin,
stdout, or files. The code should demonstrate how to communicate bidi-
rectionally between event loops (requests and acknowledgments) and how to
shut down event loops in a clean way. Be creative!
Code Requirements
• The framework must comply strictly to the C11 standard. You can
ensure compliance by using gcc flags such as -std=c11 and -pedantic.
• The framework must be POSIX compliant. In particular, the thread-
ing has to be based on the <pthread.h> API.
• The user interface of your framework should be contained in the
"elf_interface.h" header file. The framework should be compiled
as a static library.
• The project must be organized in a folder os_final_<name> contain-
ing a Makefile with build, run, and clean targets. The folder has be
submitted as compressed tar.gz or tar.bz2 archive. After downloading,
the following commands should produce and run the executable.
$> tar -xf os_final_ohl.tar.bz2
$> cd os_final_ohl
© 2022 Stephan Ohl. All rights reserved.
Operating Systems, Fall 2022 3 / 3 Final Project
$> make build
$> make run