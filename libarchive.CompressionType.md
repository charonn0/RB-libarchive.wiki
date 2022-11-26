# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CompressionType

## Enumeration
```realbasic
Protected Enum CompressionType
  All
  BZip2
  Compress
  GRZip
  GZip
  LRZip
  LZ4
  LZip
  LZMA
  LZOP
  None
  RPM
  UUEncoded
  XZ
  ZStd
```

## Remarks
Used in to indicate an archive's compression filter. The compression filter applies to the archive as a whole, not individual entries. Per-entry compression parameters, when supported by the archive format, are controlled by properties of the appropriate subclass of [ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader) and [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter).

For example, GZip is a compression filter you can apply to TAR archives to produce .tar.gz compressed archives. 
