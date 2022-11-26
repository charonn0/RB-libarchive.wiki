# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).SetFilter

## Method Signature
```realbasic
 Protected Sub SetFilter(Compressor As libarchive.CompressionType)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use for the archive.|

## Remarks
Sets the compression type. Must be called before the archive is created.

## See also
* [ArchiveWriter.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)