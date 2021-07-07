# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CreateArchive

## Method Signatures
```xojo
 Protected Function CreateArchive(Archive As FolderItem, Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType) As libarchive.ArchiveWriter
 Protected Function CreateArchive(WriteTo As Writeable, Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType) As libarchive.ArchiveWriter
```

## Parameters
### `CreateArchive(FolderItem, libarchive.ArchiveType, libarchive.CompressionType)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`FolderItem`|A file to create the archive in.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format to use.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

### `CreateArchive(Writeable, libarchive.ArchiveType, libarchive.CompressionType)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|`Writeable`|A stream to create the archive in.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format to use.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

## Return value
Returns an instance of [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter) on success. On error an exception will be raised.

## Remarks
Constructs a generic `ArchiveWriter`.