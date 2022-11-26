# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry).ExtractPath

## Method Signature
```realbasic
 Function ExtractPath(RelativeRoot As FolderItem, CreateMissingDirectories As Boolean) As FolderItem
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RelativeRoot|`FolderItem`|The root of the directory tree being extracted into.|
|CreateMissingDirectories|`Boolean`|If `True` then missing subdirectories of `RelativeRoot` are created automatically.|

## Return value
On success this method returns a `FolderItem` corresponding to the `RelativeRoot` + `Me.PathName`. On failure returns `Nil`.

## Remarks
Generates a `FolderItem` by concatenating the `RelativeRoot` path and the [PathName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveEntry.PathName) property. If `CreateMissingDirectories` is `True` then subdirectories are created as needed within `RelativeRoot`; otherwise a missing subdirectory will cause the operation to fail (return `Nil`.) Only parent directories are created; the final name in the path (i.e. the file that will be extracted into) is not created.
