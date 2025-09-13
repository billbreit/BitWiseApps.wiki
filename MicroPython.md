## Under Construction

MicroPython ( 'mpy' ) considerations, actually __many__ considerations ...

I wish people would stop saying that MicroPython is a "full implementation" of Python or even a "full implementation" of Python builtin functions ( not imported ).  I'm sure they mean well but it ain't so, for example no str.zfill and many more.  It's a "very fast and very small implementation" of Python builtin functions - else it wouldn't be able to flash into about a megabyte ( now 1.6 Meg in 'full build' of mpy version 1.26 ).  In any case, many mpy applications will run in 256K of memory. It's great and well worth the effort for a Python programmer to learn ... but it takes a small learning curve to get there.  Forewarned.

### Tips and Tricks

* Functional Over Object-Oriented Design
* Choose a NamedTuple over a Class for a collection of instances ( wrap if necessary )
* Use a Class def for a stateful singleton instance ( or two )
* Eliminate globals down to a a bare one ( or two ) 
* Memory, Memory, Memory

### MicroPython File System

Most MicroPython applications run on a micro-controller with no operating system - it must function like a small operating system in itself, particularly in the filesystem. Hoops must be jumped on order to keep compatibility with Python, in part by using filesystem-level commands like mount/unmount in the os module.  Version 1.23 moves mount/unmount from os to a vfs modules, likely to make things much easier once I get used to it.

I'm still unclear why, but I've had problems with os.chdir which always defaults to '/' on mpy.  It seems to be  like 're-rooting' a filesystem in Linux, not to be done lightly.  The vfs module may fix that, and make my fsutils module a thing of the past ( however unlikely ).
