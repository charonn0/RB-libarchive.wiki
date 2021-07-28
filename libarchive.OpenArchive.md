# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).OpenArchive

## Method Signatures
```xojo
 Protected Function OpenArchive(Archive As FolderItem, Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType) As libarchive.ArchiveReader
 Protected Function OpenArchive(Archive As MemoryBlock, Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType) As libarchive.ArchiveReader
 Protected Function OpenArchive(Archive As Readable, Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType) As libarchive.ArchiveReader
```

## Parameters
### `OpenArchive(FolderItem, libarchive.ArchiveType, libarchive.CompressionType)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`FolderItem`|A file containing the archive to read.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format to use.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

### `OpenArchive(MemoryBlock, libarchive.ArchiveType, libarchive.CompressionType)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`MemoryBlock`|A `MemoryBlock` to create the archive in.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format to use.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

### `OpenArchive(Readable, libarchive.ArchiveType, libarchive.CompressionType)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`Readable`|A stream to create the archive in.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format to use.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

## Return value
Returns an instance of [ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader) on success. On error an exception will be raised.

## Remarks
Constructs a generic `ArchiveReader`.

## See also
* [ReadArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ReadArchive) method