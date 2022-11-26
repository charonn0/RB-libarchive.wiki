# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).WriteEntryDataBlock

## Method Signature
```realbasic
 Protected Sub WriteEntryDataBlock(Block As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Block|`MemoryBlock`|The next block of data to be written to the archive.|

## Remarks
Writes bytes to the archive entry. The entry header must have already been written and the entry data cannot have yet been marked as finished.

## See also
* [ArchiveWriter.WriteEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryHeader)
* [ArchiveWriter.WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished)