# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CreateAsArchive

## Method Signature
```realbasic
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

### Calling syntax
This is a [class extension method](https://documentation.xojo.com/api/language/extends.html#extends). It gets called on an instance of `FolderItem`, for example:

```realbasic
  Dim f As FolderItem = SpecialFolder.Desktop.Child("archive.zip")
  Dim writer As libarchive.ArchiveWriter = f.CreateAsArchive()
```

## See also
* [CreateArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateArchive) method