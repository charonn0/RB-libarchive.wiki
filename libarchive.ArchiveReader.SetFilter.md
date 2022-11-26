# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).SetFilter

## Method Signature
```realbasic
 Protected Sub SetFilter(Compressor As libarchive.CompressionType)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use for the archive.|

## Remarks
Sets the compression type. Must be called before the archive is opened.

## See also
* [ArchiveReader.SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)