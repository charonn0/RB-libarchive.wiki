# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CompressionType

## Enumeration
```realbasic
Protected Enum EntryType
  File
  Directory
  FileLink
  DirectoryLink
  Socket
  CharacterSpecial
  BlockSpecial
  FIFO
  UndefinedLink
  Unknown
```

## Remarks
Used in to indicate the type of entries within an archive. Not all archive formats support all types of entry.
