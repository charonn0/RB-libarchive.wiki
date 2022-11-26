# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).SetOptions

## Method Signature
```realbasic
 Function SetOptions(Options() As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Options|`String` array|An array of option strings.|

## Return value
Returns `True` on success. Check [ArchiveWriter.LastError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError) if this method returns `False`.

## Remarks
Sets several compression and/or archive options at once. Must be called before the archive is created. 

Individual options have one of the following forms:
* `"option=value"`<br />
The option/value pair will be provided to every module. Modules that do not accept an option with this name will ignore it.
* `"option"`<br />
The option will be provided to every module with a value of “1”.
* `"!option"`<br />
The option will be provided to every module with a NULL value. 
* `"module:option=value"`, `"module:option"`, `"module:!option"`<br />
As above, but the corresponding option and value will be provided only to modules whose name matches module.

## See also
* [ArchiveWriter.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [ArchiveWriter.SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [ArchiveWriter.SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)