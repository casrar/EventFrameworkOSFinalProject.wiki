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
