# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).SetMetaData

## Method Signature
```realbasic
 Protected Sub SetMetadata(FromFile As FolderItem, RelativeRoot As FolderItem)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FromFile|`FolderItem`|The file whose metadata should be copied.|
|RelativeRoot|`FolderItem`|The root of the directory tree being archived.|

## Remarks
Call this method to populate the various metadata properties ([AccessTime](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry.AccessTime), etc.) by copying the values of `FromFile`. If `RelativeRoot` is not `Nil` then the [PathName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry.PathName) property will be populated with a relative path, otherwise the `PathName` will set to `FromFile.Name`.