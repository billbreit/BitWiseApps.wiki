## TableStore and DataStore Classes

The TableStore class is a small table store with relational-like functions based on the TupleStore class.  It implements the basic column name with defaults structure and accepting and emitting namedtuple types of TupleStore, plus:

* Column Types - python types plus user defined-types
* Unique Keys - multi-column list of column name, the 'name' of the row other than row[22] or whatever the slot number.
* Persistence ( on demand ) using JSON.
* and, using the DataStore class as a database of tables, maintain parent/child references between tables.

The TableStore and DataStore classes are suitable for a //small// dataset, maybe a few hundred rows on limited-memory micro-controllers (  200 rows X 200B/row ~= 40K, depending on qstr, etc. ).  On a modern desktop/laptop, a thousand rows might be supported, maybe more depending use of Indexer class for rapid access. 

An example of use ( to be expanded ):

```python
tdef = TableDef(tname = 'People', filename = 'people', unique=['name'],
                     col_defs = [ColDef(cname='name', default=None, ptype=str),
                                 ColDef(cname='address', default='<unknown>', ptype=str),
                                 ColDef(cname='phone', default='<unknown>' ptype=str),
ts = TableStore(tdef)
``````

For example, a list of list for ['name', 'address', 'phone']:

```python
people = [[ 'Bob', '733 Main Street', '123-456-7890' ],
          [ 'Mary', '22 Any Avenue', '123-456-2222' ],
          [ 'Sue', '11 My Way', '123-456-2222' ]]
          
ts.extend(people)
```

Getting/Setting:

```python
ts.get(['Mary'], 'address' ) would return '22 Any Avenue'              
ts.set(['Mary'], 'address', '444 Peyton Place' ) 
ts.get(['Mary'], 'address' ) would return '444 Peyton Place'                 
          
ts.get_key(['Bob']) would return ['Bob', '733 Main Street', '123-456-7890']
```

The ListStore and TupleStore base classes provide lower-level storage, access and list indexing, such as:

```ts.find('name','Mary')```

would return 1, the slot number for the 'Mary' row. 

```ts.find_all('address','123-456-2222')```

would return [ 1, 2 ], the slot numbers for 'Mary' and 'Sue'.
       
The Indexer class is a much faster indexing store for tuples. Note that indexer can consume large amounts of memory and is probably too memory-intensive for a 256K class platform.
   
The ListStore and TupleStore classes can provide something like a cross-platform version of ```namedlist.py``` in micropython environments, when Python dataclass is not available.  
 




