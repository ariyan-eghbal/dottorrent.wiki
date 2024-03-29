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
`.torrent` file is called Metainfo file. The Metainfo file is a bencoded dictionary.  
Currently there are two official versions of Metainfo but some clients added additional keys to the file which are not a part of official specification, also there are some patches which are accepted and add features to the torrent files but they may not be supported by all clients.  

- **announce**: The announce URL of the tracker (String)
- **announce-list**: this is an [extension to the official specification](http://bittorrent.org/beps/bep_0012.html), if this exists and client supports it, the `accounce` field is ignored, but still it is client's choice (list of lists of strings - Optional).
- **creation date**: Unix timestamp for creation time of the torrent (Integer - Optional)
- **comment**: Free style Comments (String - Optional)
- **created by**: name and version of the program used to create the .torrent (String - Optional)
- **encoding**: encoding used to strings in .torrent file (String - Optional)
- **info**: dictionary that describes the meta information of the torrent. (Dictionary)
## info dictionary
- **piece length**: number of bytes in each piece (integer)
- **pieces**: 20-byte SHA1 hash values for all pieces are concatenated together **without** any type of encoding in this key (string)
- **private**: Boolean represented as integer which indicates if the torrent is private or not. (Integer - Optional)
    - for true client only contacts with trackers explicitly described in the torrent file. If false, the client may obtain peer from other sources like PEX peer exchange and DHT. 
- **name**: Suggested name for saving torrent on disk, can be either a filename or directory name (String - Optional)
- **length**: length of the torrent file, only when torrent is a single file torrent (Integer - either this or `files` is mandatory)
- **md5sum**: 32 character hex representation of MD5 hash of the file when torrent is a single file torrent, this is non standard and only some clients use it (String - Optional)
- **files**: a list of dictionaries which contains information about each file in the torrent (Dictionary - either this or `length` is mandatory)  
    When the torrent is a multi-file torrent this key exists instead of the length key. for multi-file torrent the protocol threads it like a single file torrent with all files concatenated together to form a single file so all other information which is needed to be calculated for files and is not a list should be calculated from concatenation of the files with the order stated in the `files` key.  
    The `files` key consists of three sub keys:  
    - **length**: length of the torrent file (Integer)
    - **md5sum**: 32 character hex representation of MD5 hash of the file, this is non standard and only some clients use it (String - Optional)
    - **path**: a list of strings which form the complete directory tree for that file, this means last item is the filename (List of Strings)



# Other Information