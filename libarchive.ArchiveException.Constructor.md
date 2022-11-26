# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveException](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveException).Constructor

## Method Signatures
```realbasic
 Sub Constructor(Archive As libarchive.Archive)
 Sub Constructor(Entry As libarchive.ArchiveEntry)
 Sub Constructor(Stream As MemoryStream)
 Sub Constructor(ErrorCode As Integer)
```

## Remarks
Constructs a ArchiveException from the `Archive`, `Entry`,  `Stream`, or `ErrorCode`.