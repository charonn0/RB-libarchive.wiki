# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).MoveNext

## Method Signatures
```realbasic
 Function MoveNext(WriteTo As Writeable) As Boolean
 Function MoveNext(WriteTo As Int32) As Boolean
```

## Parameters
### `MoveNext(Writeable)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|`Writeable`|An object that implements the `Writeable` class interface to which data will be written.|

## Parameters
### `MoveNext(Int32)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|`Int32`|A file descriptor to which data will be written.|


## Return value
Returns `True` on success. Check [ArchiveReader.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Reads the currently selected entry into the `WriteTo` parameter and then advances the selection to the next item in the archive, if any.

