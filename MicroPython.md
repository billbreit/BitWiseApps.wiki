### MicroPython Issues

MicroPython ( 'mpy' ) considerations, actually **many** considerations ...

I wish people would stop saying that MicroPython is a "full implementation" of Python or even a "full implementation" of Python builtin functions ( not imported ).  I'm sure they mean well but it ain't so, for example no str.zfill and many more.  It's a "very fast and very small implementation" of Python builtin functions - else it wouldn't be able to flash into about a megabyte ( now 1.6 Meg in 'full build' of mpy version 1.26 ).  

In any case, many mpy applications will run in 256K of memory. It's great and well worth the effort for a Python programmer to learn ... but it takes a small learning curve to get there.  Forewarned.

### Tips and Tricks 

* Functional Over Object-Oriented Design
* Choose a NamedTuple over a Class for a collection of instances ( wrap if necessary )
* Use a Class def for a stateful singleton instance ( or two )
* Eliminate globals down to a a bare one ( or two ) 
* Memory, Memory, Memory

### MicroPython File System

Most MicroPython applications run on a micro-controller with no operating system - it must function like a small operating system in itself, particularly in the filesystem. Hoops must be jumped on order to keep compatibility with Python, in part by using filesystem-level commands like mount/unmount in the os module.  Version 1.23 moves mount/unmount from os to a vfs modules, likely to make things much easier once I get used to it.

I'm still unclear why, but I've had problems with os.chdir which always defaults to '/' on mpy.  It seems to be  like 're-rooting' a filesystem in Linux, not to be done lightly.  The vfs module may fix that, and make my fsutils module a thing of the past ( however unlikely ).

### The Mysteries of Garbage Collection

THe RPZeroClub demo consumes about 50K ( after many rounds of forced gc collection ) on RP Pico and about 54K on the ESP32.

In a db test script importing the RPZeroClub DB class, creating an instance and doing a db.load_all, the memory runs at 60K on the Pico and 132K on the ESP32.

Apparently, memory collection policies vary a lot depending on memory available ( 256K versus 512K ), which makes sense.  Less fiddling with dangling references and more on user workload.

The conclusion ? Garbage collection ( gc ) is a mysterious beast.      

After dumping all the tables to lists of namedtuples and deleting the original database and the DataStore class, the difference was reported at somewhere around 3-5K.  The low number is hard to believe, the high may be too low, but apparently an instance of DataStore and seven TableStores ( class hierarchy ListStore->TupleStore->TableStore ) is consuming less than 6K (8K?) of memory - that is, 6K more than the same data in lists of named tuples, which I take to be fairly optimal.

Looked at from the another direction, a non-trivial collection of data in a DataStore structure consumes about 80-90% of total memory used, over the memory used by the base class.  Good news for the original project objectives. :-)

The ESP32 has a 'bdev' object that represents the storage device, optimized apparently ( with a 60K buffer ? ). The load part of the timeline is noticeably faster than the RP Pico.            

I still can't explain the 10K creep on the Pico.  System versus user heap allocation maybe ?    

### The Persistence of Memory

So far, the minimal platform for running BitWiseApp demos is a Raspberry Pi Pico with a ( theoretical ) 256K of memory.

The internal structures of interlocking integers necessary for implementing cross-references can consume a significant amount of memory.  The Indexer class associated with TupleStore are implemented as a dictionary of columns with an embedded dictionary of values keys and an integer representing values in rows of the TupleStore.  The IOEngine class implements cross-references for forward/backward mapping between Keys-Conditions-Actions ( 'xrefs' ) - this consumes a significant amount of memory.  The phrase "significant amount of memory" is defined as about 40K and up.

But how much of the 256K is actually available for user applications in the first place ?  Not 256KB !

Of the 256K, the memory budget roughly breaks down as:

|Memory Type | Size |
|-------|-------| 
| Total Memory | 256K |
| Basic Heap | - 80K |
| Reserve Free Mem | - 30K |
| Actual Usable Mem | 150K |

The small demos of BitWiseApps will run hypothetically in the 150K **actually availible** on a RP Pico, however, subtract  another couple dozen K for device imports and supporting code, plus a DataStore instance with a 15K import + maybe 40K of data and indexes and then add another 40K+ for IOMapper/IOEngine import, instances and xrefs - memory gets rather tight.

The minimum platform for an actual working IOEngine app may need to be be a Pico 2 ( with a **staggering** 512K of memory ! ).  It reports 420K free memory, maybe equivalent to 380K usable, also allowing for the lazy gc / heap creep strategies employed in more memory-blessed platforms.  On the other hand, there will be ample opportunities to decrease memory footprint.  We'll see.  


