# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).WriteArchive

## Method Signatures
```xojo
 Protected Sub WriteArchive(Archive As libarchive.ArchiveWriter, ToArchive() As FolderItem, RelativeRoot As FolderItem)
 Protected Sub WriteArchive(Archive As libarchive.ArchiveWriter, TargetDirectory As FolderItem)
```

## Parameters
### `WriteArchive(libarchive.ArchiveWriter, FolderItem(), FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|Archive|[ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter)|An [already opened](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateArchive) `ArchiveWriter` to write to.|
|ToArchive|`FolderItem` array|A list of files to be archived.|
|RelativeRoot|`FolderItem`|The root of the directory tree; used to generate a relative path.|

### `WriteArchive(libarchive.ArchiveWriter, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|Archive|`ArchiveWriter`|An [already opened](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateArchive) `ArchiveWriter` to write to.|
|TargetDirectory|`FolderItem`|A directory to be recursively archived.|

## Remarks
Adds the files in the `ToArchive()` parameter, or contained within the `TargetDirectory` parameter, to the specified `ArchiveWriter`.

## See also
* [ReadArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ReadArchive) method