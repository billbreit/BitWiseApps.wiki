## Under Construction

MicroPython ( 'mpy' ) considerations, actually __many__ considerations ...

I wish people would stop saying that MicroPython is a "full implementation" of Python or even a "full implementation" of Python builtin functions ( not imported ).  I'm sure they mean well but it ain't so, for example no str.zfill and many more.  It's a "very fast and very small implementation" of Python builtin functions - else it wouldn't be able to flash into about a megabyte and run in 256K of memory. It's great and well worth the effort for a Python programmer to learn ... but it takes a small learning curve to get there.  Forewarned.
      

### Tips and Tricks

* Functional Over Object-Oriented Design
* Choose a NamedTuple over a Class for a collection of instances ( wrap if necessary )
* Use a Class def for a stateful singleton instance ( or two )
* Eliminate globals down to a a bare one ( or two ) 
* Memory, Memory, Memory
  