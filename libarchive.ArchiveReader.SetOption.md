# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).SetOption

## Method Signatures
```realbasic
 Function SetOption(OptionName As String, OptionValue As String) As Boolean
 Protected Function SetOption(FilterOrFormatModule As String, OptionName As String, OptionValue As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FilterOrFormatModule|`String`|The filter or format module to set an option for. For example `"bzip2"`. When called on the public API, all filter and format modules will be offered the option.|
|OptionName|`String`|The option to set. For example `"compression-level"`.|
|OptionValue|`String`|The option value to set. For example `"9"`.|

## Return value
Returns `True` on success. Check [ArchiveReader.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets an option for the specified compression filter or archive format. Must be called before the archive is opened. 

## See also
* [ArchiveReader.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* [ArchiveReader.SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* [ArchiveReader.SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOptions)