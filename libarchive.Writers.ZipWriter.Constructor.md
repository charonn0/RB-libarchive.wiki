# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).[ZipWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.ZipWriter).Constructor

## Method Signatures
```realbasic
 Sub Constructor(File As FolderItem,    Compressor As libarchive.CompressionType)
 Sub Constructor(Buffer As MemoryBlock, Compressor As libarchive.CompressionType)
 Sub Constructor(WriteTo As Writeable,  Compressor As libarchive.CompressionType)
```


## Parameters
|Name|Type|Comment|
|----|----|-------|
|File/Buffer/WriteTo|`FolderItem`, `MemoryBlock`, or `Writeable`|The output stream to create an archive in.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use on the archive.|


## Remarks
Constructs a `ZipWriter` for writing a zip archive. The `Compressor` argument should be `CompressionType.All` since zip archives use internal compression. Set [ZipWriter.Compressed](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.ZipWriter.Compressed) to False to disable compression.