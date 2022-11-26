# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ReadArchive

## Method Signatures
```realbasic
 Protected Function ReadArchive(ArchiveFile As FolderItem, ExtractTo As FolderItem) As libarchive.ArchiveEntry()
 Protected Function ReadArchive(Archive As libarchive.ArchiveReader, ExtractTo As FolderItem) As libarchive.ArchiveEntry()
```

## Parameters
### `ReadArchive(FolderItem, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|ArchiveFile|`FolderItem`|The archive file to extract.|
|ExtractTo|`FolderItem`|The directory to extract into.|

### `ReadArchive(libarchive.ArchiveReader, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|Archive|[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader)|An [already opened](https://github.com/charonn0/RB-libarchive/wiki/libarchive.OpenArchive) `ArchiveReader` to extract from.|
|ExtractTo|`FolderItem`|The directory to extract into.|


## Return value
Returns an array of zero or more [ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry) objects corresponding to the extracted files and directories.

## Remarks
Reads an archive and extracts it into the ExtractTo directory. 

## See also
* [WriteArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.WriteArchive) method