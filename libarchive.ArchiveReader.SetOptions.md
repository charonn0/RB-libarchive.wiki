# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).SetOptions

## Method Signature
```xojo
 Protected Function SetOptions(Options() As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Options|`String` array|An array of option strings.|

## Return value
Returns `True` on success. Check [ArchiveReader.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets several compression and/or archive options at once. Must be called before the archive is opened. 

## See also
* [ArchiveReader.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* [ArchiveReader.SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* [ArchiveReader.SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOption)