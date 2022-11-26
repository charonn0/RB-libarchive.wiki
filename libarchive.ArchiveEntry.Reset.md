# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).Reset

## Method Signature
```realbasic
 Sub Reset(Optional FromFile As FolderItem, Optional RelativeRoot As FolderItem)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FromFile|`FolderItem`|Optional. A file whose metadata should be copied..|
|RelativeRoot|`FolderItem`|The root of the directory tree being extracted into.|

## Remarks
Resets the metadata of the entry, optionally re-populating it with the `FromFile` and `RelativeRoot` parameters.
