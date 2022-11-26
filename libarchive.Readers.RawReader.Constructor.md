# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Readers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers).[RawReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader).Constructor

## Method Signatures
```realbasic
 Sub Constructor(File As FolderItem, Compressor As libarchive.CompressionType)
 Sub Constructor(Buffer As MemoryBlock, Compressor As libarchive.CompressionType)
 Sub Constructor(ReadFrom As Readable, Compressor As libarchive.CompressionType)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|File/Buffer/ReadFrom|`FolderItem`, `MemoryBlock`, or `Readable`|A compressed data stream to read.|


## Remarks
Constructs a "raw" archive reader. "Raw" archives are compressed data streams that are not actually part of an archive. 