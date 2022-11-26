# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).SetOption

## Method Signatures
```realbasic
 Function SetOption(OptionName As String, OptionValue As String) As Boolean
 Protected Function SetOption(FilterOrFormatModule As String, OptionName As String, OptionValue As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FilterOrFormatModule|`String`|The filter or format module to set an option for. For example `"bzip2"`. When called on the public API, all format modules will be offered the option.|
|OptionName|`String`|The option to set. For example `"compression-level"`.|
|OptionValue|`String`|The option value to set. For example `"9"`.|

## Return value
Returns `True` on success. Check [ArchiveWriter.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets an option for the specified compression filter or archive format. Must be called before the archive is created. 

## See also
* [ArchiveWriter.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [ArchiveWriter.SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [ArchiveWriter.SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)