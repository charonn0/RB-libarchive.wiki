# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).Extract

## Method Signatures
```xojo
 Function Extract(Output As FolderItem) As Boolean
 Function Extract(Flags As Int32) As Boolean
```

## Parameters
#### `Extract(FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|Output|`FolderItem`|A file to extract the entry into.|

#### `Extract(libarchive.Archive)`
|Name|Type|Comment|
|----|----|-------|
|Flags|`Int32`|Extraction flags.|

## Remarks
Extracts the entry into the specified `FolderItem` or into the current working directory.
