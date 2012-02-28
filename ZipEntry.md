The ZipEntry is more than a structure representing the entry inside the zip file. Beside the normal attributes and headers a entry can have, the class contains a reference to the part of the file where the compressed data resides and decompresses it when requested.

#### [String] String entryName
#### [String] name
#### [Buffer] Buffer extra
#### [String] String comment
#### [Boolean] isDirectory
#### [Buffer] Buffer compressedData
#### [Buffer] Buffer data
#### [EntryHeader] Buffer header
#### [Buffer] packHeader( )
#### [String] toString( )