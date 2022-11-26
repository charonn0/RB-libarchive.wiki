# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).GetPassword

## Event Signature
```realbasic
 Event Function GetPassword(ByRef ArchivePassword As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ArchivePassword|`String` reference|Copy the password into this parameter.|

## Return value
Return `True` to indicate that the password was copied into the `Password` parameter.

## Remarks
This event is raised if a password is required to decrypt an entry in the archive.

