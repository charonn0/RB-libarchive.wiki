# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).Extract

## Method Signature
```realbasic
 Function Extract(Output As FolderItem, Flags As Int32) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Output|`FolderItem`|A file to extract the entry into.|
|Flags|`Int32`|Optional. A bitmask of extraction flags.|

## Remarks
Extracts the entry into the specified `FolderItem`.
