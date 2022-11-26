# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).WriteEntryHeader

## Method Signature
```realbasic
 Protected Sub WriteEntryHeader(Entry As libarchive.ArchiveEntry)
 ```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry)|The metadata of the next entry to be written to the archive.|

## Remarks
Writes an archive header for the entry. Any previous entry must already be finished. After this method returns you may write to the entry using [WriteEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryDataBlock) and then finish the entry by calling [WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished).