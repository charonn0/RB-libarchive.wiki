# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).ReadEntryData

## Method Signatures
```realbasic
 Protected Function ReadEntryData(WriteTo As Int32) As Boolean
 Protected Function ReadEntryData(WriteTo As Writeable) As Boolean
```

## Parameters
### `ReadEntryData(Int32)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|`Int32`|A platform-specific file descriptor to which data will be written.|

### `ReadEntryData(Writeable)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|`Writeable`|An object that implements the `Writeable` class interface to which data will be written.|

## Return value
Returns `True` on success. Check [ArchiveReader.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Reads bytes from the archive and writes them to the specified object or descriptor.

## See also
* [ArchiveReader.ReadEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryDataBlock)
* [ArchiveReader.SkipEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SkipEntryData)