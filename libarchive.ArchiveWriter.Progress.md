# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).Progress

## Event Signature
```realbasic
 Event Function Progress(Entry As libarchive.ArchiveEntry, Position As Int64) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry)|The entry that is being written to the archive.|
|Position|`Int64`|The current position in the entry.|

## Return value
Return `True` to abort the operation.

## Remarks
This event is raised one or more times for each entry in the archive as it is being written.

