# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).WriteArchive

## Method Signatures
```xojo
 Protected Sub WriteArchive(Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType, ToArchive() As FolderItem, OutputFile As FolderItem, RelativeRoot As FolderItem, Password As String = "", Overwrite As Boolean = False)
 Protected Sub WriteArchive(Archivist As libarchive.ArchiveType, Compressor As libarchive.CompressionType, TargetDirectory As FolderItem, OutputFile As FolderItem, Password As String = "", Overwrite As Boolean = False)
 Protected Sub WriteArchive(Archive As libarchive.ArchiveWriter, ToArchive() As FolderItem, RelativeRoot As FolderItem, Password As String = "")
 Protected Sub WriteArchive(Archive As libarchive.ArchiveWriter, TargetDirectory As FolderItem, Password As String = "")
```

## Parameters
### `WriteArchive(libarchive.ArchiveType, libarchive.CompressionType, FolderItem(), FolderItem, FolderItem, String, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|Archivist|[ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveType)|The archive format.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter.|
|ToArchive|`FolderItem` array|A list of files to be archived.|
|OutputFile|`FolderItem`|The file to be created.|
|RelativeRoot|`FolderItem`|The root of the directory tree; used to generate a relative path.|
|Password|`String`|Optional. The encryption password to use.|
|Overwrite|`Boolean`|Optional. The If `True`, then the `OutputFile` will be overwritten if it exists.|

### `WriteArchive(libarchive.ArchiveType, libarchive.CompressionType, FolderItem, FolderItem, String, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|Archivist|`ArchiveType`|The archive format.|
|Compressor|`CompressionType`|The compression filter.|
|TargetDirectory|`FolderItem`|A directory to be recursively archived.|
|OutputFile|`FolderItem`|The file to be created.|
|Password|`String`|Optional. The encryption password to use.|
|Overwrite|`Boolean`|Optional. The If `True`, then the `OutputFile` will be overwritten if it exists.|

### `WriteArchive(libarchive.ArchiveWriter, FolderItem(), FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|Archive|[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter)|The archive to write to.|
|ToArchive|`FolderItem` array|A list of files to be archived.|
|RelativeRoot|`FolderItem`|The root of the directory tree; used to generate a relative path.|
|Password|`String`|Optional. The encryption password to use.|

### `WriteArchive(libarchive.ArchiveWriter, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`ArchiveWriter`|The archive to write to.|
|TargetDirectory|`FolderItem`|A directory to be recursively archived.|
|Password|`String`|Optional. The encryption password to use.|

## Remarks
Creates an archive of the specified type and then adds the files in the `ToArchive()` parameter, or contained within the `TargetDirectory` parameter, with paths relative to the `RelativeRoot` parameter.

## See also
* [ReadArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ReadArchive) method