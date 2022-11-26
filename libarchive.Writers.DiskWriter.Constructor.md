# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).[DiskWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.DiskWriter).Constructor

## Method Signature
```realbasic
 Sub Constructor(Output As FolderItem, Flags As Int32 = 0)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Output|`FolderItem`|A directory to extract into.|
|OptionMask|`Int32`|Optional. A bit mask of `ARCHIVE_EXTRACT_*` constants.|

## Remarks
Constructs a new `DiskWriter` that will create files and directories within the `Output` directory.
