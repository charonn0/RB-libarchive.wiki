# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).ExtractProgress

## Event Signature
```xojo
 Event Function ExtractProgress(Item As libarchive.ArchiveEntry, Position As Int64) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry)|The entry that is being extracted.|
|Position|`Int64`|The current position in the entry.|

## Return value
Return `True` to abort the operation.

## Remarks
This event is raised one or more times for each entry in the archive as it is being extracted.

