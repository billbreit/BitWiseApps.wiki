
### ListStore Base Class

A column-oriented data structure that uses bitwise operations for various types of feature extraction and indexing.  It should provide a solid basis for subclassing and extensions.  

![ListStore Diagram](https://github.com/billbreit/BitWise/blob/main/docs/ListStore032.png)

The much-simplified diagram above shows the basic structures and a few features such as tracking changes to columns and rows using bitint type of mappings into the list columns.

The usual list-like methods are supported: append, extend, pop, etc. ( except for list method remove, which makes no sense in this usage ).  There are also additional get/set methods plus get_column, get_row, get_rows.  To some extent, ListStore will support both primitive list operations and specialized methods like get/set.  

For instance, the cell row 0/column 3 could be accessed by either ```ls._store[2][0]``` or ```ls.get(0, 'Col Name 3')```.  Or fetch an entire row with ```ls.get_row(0)```.  Or an entire column with: ```ls.get_column( 'Col Name 3')'''.

There are also list.index based methods like ```find``` and ```find_all``` functions, which are slower than indexing but consume less memory.  

### Indexer Class 

The indexing function is working but primitive. After building an index, queries like ```ls.index('Col Name 1', 'XXX')``` might return an integer representing rows for all occurrences of 'XXX' in 'Col Name 1', such as b0101 or ```bitindexes(b0101)``` -> rows [ 0, 2].  The integers returned can be combined with logical operations, such as ```ls.index('Col Name 1', 'XXX') & ls.index('Col Name 2', 'YYY')```, equivalent to b0101 & b1100 -> b0100, or row [2].

Indexing can consume a large amount of memory on a micro-controller, so there is a second 'find_all' mechanism.  For example,
```ls.find_all('Col Name 1', 'XXX')``` would return a list of integers [ 0, 2], similar to a list.index query, slower but consuming no additional memory.  

Complex set logic operations can be implemented by converting the integer lists to sets of integers and using set 'intersection' type set operations.         

## TupleStore Class

TupleStore is largely the same as ListStore, but emits namedtuples rather than lists. It's most important role is as the base class for TableStore.

In MicroPython, the namedtuple class is very primitive, no defaults, no namedtuple._fields method, etc.  TupleStore is intended to manage lists of namedtuples, as a memory-friendly replacement for lists of objects, typically with less than 1/2 the footprint of objects.  

![TupleStore Diagram](https://github.com/billbreit/BitWise/blob/main/docs/tuplestore111.jpg)

The diagram shows the same basic structure as ListStore and examples of the list-like methods common to both.

A new feature will provide JSON file storage for the ListStore base class using the new JSONFileLoader class, which can prepare and restore non-JSONable python types to/from a stored file.  Examples are tuple and namedtuple, fairly minor ```list-> tuple``` type conversions or ```bytes->str``` / ```str->bytes``` to allow for storage of bytes. Dynamic objects might be saved/restored via a dictionary ( within the attribute dictionary ) of value tuples for recreating the object, if it's worth the effort.     

Many changes to come ... maybe even a demo of a ChangeManager or ChangeAgent wrapper around ListStore for notification of changes ( for the Raspberry Pi Zero Owners Club ! ) 
