# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).[DiskWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.DiskWriter).SetOptions

## Method Signature
```realbasic
 Function SetOptions(OptionMask As Int32) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionMask|`Int32`|A bit mask of `ARCHIVE_EXTRACT_*` constants.|

## Return value
Returns `True` on success. Check [ArchiveWriter.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets several ARCHIVE_EXTRACT options at once. Must be called before the archive is created. 
