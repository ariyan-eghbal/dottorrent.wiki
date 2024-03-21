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
### Byte String

# Structure
# Other Informations