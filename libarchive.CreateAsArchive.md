# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CreateAsArchive

## Method Signature
```xojo
 Function CreateAsArchive(Extends Archive As FolderItem, Archivist As libarchive.ArchiveType = libarchive.ArchiveType.All) As libarchive.ArchiveWriter
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Archive|`FolderItem`|A file to create the archive in.|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|Optional. The archive format to use.|

## Return value
Returns an instance of [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter) on success. On error an exception will be raised.

## Remarks
Constructs a generic `ArchiveWriter`. If the `ArchiveType` is not specified then it will be inferred from the file name if possible.

### Syntax
This is an [extension method](https://docs.xojo.com/Extends) of the `FolderItem` class. Call it on the `FolderItem` you want to create the archive in:

```xojo
  Dim output As FolderItem = SpecialFolder.Desktop.Child("output.zip")
  Dim writer As libarchive.ArchiveWriter = output.CreateAsArchive()
```

## See also
* [CreateArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateArchive) method