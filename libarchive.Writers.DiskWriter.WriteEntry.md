# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).[DiskWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.DiskWriter).WriteEntry

## Method Signatures
```realbasic
 Sub WriteEntry(Entry As libarchive.ArchiveEntry, Source As Readable)
 Sub WriteEntry(Entry As libarchive.ArchiveEntry, Source As libarchive.ArchiveReader)
```

## Parameters
### `WriteEntry(libarchive.ArchiveEntry, Readable)`
|Name|Type|Comment|
|----|----|-------|
|Entry|[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry)|The metadata of the entry to be written.|
|Source|`Readable`|A `Readable` object from which the file data will be read.|

### `WriteEntry(libarchive.ArchiveEntry, libarchive.ArchiveReader)`
|Name|Type|Comment|
|----|----|-------|
|Entry|`ArchiveEntry`|The metadata of the entry to be written.|
|Source|[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader)|An `ArchiveReader` object from which the file data will be read.|

## Remarks
Writes the `Source` stream (until `Source.EOF=True`) to the archive using metadata of the `Entry`.