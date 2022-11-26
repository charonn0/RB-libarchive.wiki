# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Readers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers).[RawReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader).Read

## Method Signature
```realbasic
 Function Read(Count As Integer) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|`Integer`|The number of decompressed bytes to read.|

## Return value
A `String` containing at most `Count` bytes.

## Remarks
Decompresses data from a compressed stream and returns it.

## See also
* [ArchiveReader.ReadEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryData)
* [ArchiveReader.ReadEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryDataBlock)