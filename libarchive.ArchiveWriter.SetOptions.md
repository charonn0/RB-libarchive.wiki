# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).SetOptions

## Method Signature
```xojo
 Protected Function SetOptions(Options() As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Options|`String` array|An array of option strings.|

## Return value
Returns `True` on success. Check [ArchiveWriter.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets several compression and/or archive options at once. Must be called before the archive is created. 

## See also
* [ArchiveWriter.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [ArchiveWriter.SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [ArchiveWriter.SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)