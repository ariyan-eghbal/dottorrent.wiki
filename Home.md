Torrent files are metadata container files which carry information for downloading files via Bittorrent protocol

# Serialization
Metainfo file which has the `.torrent` file extension is a simple text file which is serialized using [Bencode](https://en.wikipedia.org/wiki/Bencode) encoding
## Bencode
`Bencode` is a serialization method which supports 4 types of data:
- Integers
- Strings (Single byte char arrays)
- Lists
- Dictionaries (Sorted Hashmaps)
Everything in bencoding is text so all values are represented as ascii encoded values. 
Obviously the serialized data is processed from start to end (left to right) so current detected data type indicates how the rest of the data will be processed 
  
### Integer
Integers are always started with `i` and ended with `e` and the value is simply the text representation of the number.  
So integers has the pattern `i\d+e`   
Datatype for this should be at least 64bit long   
### Byte String
Byte Strings are started with number of bytes, then a colon and actual data after that.   
e.g. `10:abcdefghij`
### List
Lists are started with `l` and ended with `e`, in between all values are stored as concatenated bencoded version  
e.g. `[10, "Hi"]` will be encoded as `li10e2:Hie`   
Lists can be nested and an empty list is `le`
### Dictionary
Dictionary is an ordered HashMap which starts with `d` and ends with `e`, in between each element is stored as `<key><value>` which means bencoded version of key and its value are concatenated together
Dictionary keys MUST always be sorted and keys must be strings    
Dictionaries can be nested  
Empty dictionary is `de`  
e.g. `{'name': "File", 'size': 100, 'files': ['a.txt', 'b.txt']}` will be encoded as `d5:filesl5:a.txt5:b.txte4:name4:File4:sizei100ee`  

# Structure
# Other Informations