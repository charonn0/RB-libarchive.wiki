# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).WriteEntry

## Method Signature
```realbasic
 Sub WriteEntry(Entry As libarchive.ArchiveEntry, Source As Readable)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|`ArchiveEntry`|The metadata of the entry to be written.|
|Source|`Readable`|A `Readable` object from which the file data will be read.|

## Remarks
Writes the `Source` stream (until `Source.EOF=True`) to the archive using metadata of the `Entry`.