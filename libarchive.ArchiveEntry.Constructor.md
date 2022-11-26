# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).Constructor

## Method Signatures
```realbasic
 Sub Constructor(FromFile As FolderItem, Optional RelativeRoot As FolderItem)
 Sub Constructor(Optional Owner As libarchive.Archive)
 Sub Constructor(CloneFrom As libarchive.ArchiveEntry)
 Sub Constructor(CloneFrom As libarchive.ArchiveEntry, RelativeRoot As FolderItem)
```

## Parameters
#### `Constructor(FolderItem, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|FromFile|`FolderItem`|A file to copy metadata from.|
|RelativeRoot|`FolderItem`|Optional. The root of the directory tree; used to generate a relative path.|

#### `Constructor(libarchive.Archive)`
|Name|Type|Comment|
|----|----|-------|
|Owner|`Archive`|Optional. Character-set conversion information will be pulled from this archive. If not specified then an internal default character-set conversion will be used.|

#### `Constructor(libarchive.ArchiveEntry)`
|Name|Type|Comment|
|----|----|-------|
|CloneFrom|`ArchiveEntry`|An `ArchiveEntry` to duplicate.|

#### `Constructor(libarchive.ArchiveEntry, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|CloneFrom|`ArchiveEntry`|An `ArchiveEntry` to duplicate.|
|RelativeRoot|`FolderItem`|Optional. The root of the directory tree; used to generate a relative path.|

## Remarks
Create a new `ArchiveEntry`, optionally copying metadata from a file or another `ArchiveEntry` instance.
