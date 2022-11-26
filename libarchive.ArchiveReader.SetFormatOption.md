# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).SetFormatOption

## Method Signatures
```realbasic
 Function SetFormatOption(OptionName As String, OptionValue As String) As Boolean
 Protected Function SetFormatOption(FormatModule As String, OptionName As String, OptionValue As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|FormatModule|`String`|The format module to set an option for. For example `"7zip"`. When called on the public API, all format modules will be offered the option.|
|OptionName|`String`|The format option to set. For example `"compression"`.|
|OptionValue|`String`|The option value to set. For example `"bzip2"`.|

## Return value
Returns `True` on success. Check [ArchiveReader.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets an option for the specified archive format. Must be called before the archive is opened. 

## See also
* [ArchiveReader.SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormat)