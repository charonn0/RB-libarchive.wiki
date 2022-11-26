# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).SetFilterOption

## Method Signatures
```realbasic
 Function SetFilterOption(OptionName As String, OptionValue As String) As Boolean
 Protected Function SetFilterOption(FilterModule As String, OptionName As String, OptionValue As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FilterModule|`String`|The filter module to set an option for. For example `"bzip2"`. When called on the public API, all filter modules will be offered the option.|
|OptionName|`String`|The filter option to set. For example `"compression-level"`.|
|OptionValue|`String`|The option value to set. For example `"9"`.|

## Return value
Returns `True` on success. Check [ArchiveWriter.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets an option for the specified compression filter. Must be called before the archive is created. 

## See also
* [ArchiveWriter.SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilter)