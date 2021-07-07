# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ReadArchive

## Method Signatures
```xojo
 Protected Function ReadArchive(ArchiveFile As FolderItem, ExtractTo As FolderItem, Password As String = "") As libarchive.ArchiveEntry()
 Protected Function ReadArchive(Archive As libarchive.ArchiveReader, ExtractTo As FolderItem, Password As String = "") As libarchive.ArchiveEntry()
 Protected Function ReadArchive(ArchiveStream As Readable, ExtractTo As FolderItem, Password As String = "") As libarchive.ArchiveEntry()
```

## Parameters
### `ReadArchive(FolderItem, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|ArchiveFile|`FolderItem`|The archive file to extract.|
|ExtractTo|`FolderItem`|The directory to extract into.|
|Password|`String`|Optional. The archive password.|

### `ReadArchive(libarchive.ArchiveReader, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|Archive|[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader)|An instance of `ArchiveReader` to extract.|
|ExtractTo|`FolderItem`|The directory to extract into.|
|Password|`String`|Optional. The archive password.|

### `ReadArchive(libarchive.ArchiveReader, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|ArchiveStream|`Readable`|An object to read archive data from.|
|ExtractTo|`FolderItem`|The directory to extract into.|
|Password|`String`|Optional. The archive password.|

## Return value
Returns an array of zero or more [ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry) objects corresponding to the extracted files and directories.

## Remarks
Reads an archive and extracts it into the ExtractTo directory. 

## See also
* [WriteArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.WriteArchive) method