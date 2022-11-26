# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).OpenAsArchive

## Method Signatures
```realbasic
 Function OpenAsArchive(Extends Archive As FolderItem) As libarchive.ArchiveReader
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Archive|`FolderItem`|A `FolderItem` to open as an archive.|


## Return value
Returns an instance of [ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader) on success. On error an exception will be raised.

## Remarks
Constructs a generic `ArchiveReader`.

### Calling syntax
This is a [class extension method](https://documentation.xojo.com/api/language/extends.html#extends). It gets called on an instance of `FolderItem`, for example:

```realbasic
 Dim f As FolderItem = SpecialFolder.Desktop.Child("archive.zip")
 Dim reader As libarchive.ArchiveReader = f.OpenAsArchive()
```

## See also
* [OpenArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.OpenArchive) method