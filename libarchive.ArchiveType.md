# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveType

## Enumeration
```xojo
Protected Enum ArchiveType
  All=0
  Ar=&h00070000
  Cabinet=&h000C0000
  CPIO=&h0010000
  Empty=&h0060000
  ISO9660=&h0040000
  LHA=&h00B0000
  MTree=&h0080000
  RAR=&h00D0000
  RAR5=&h00100000
  Raw=&h0090000
  SevenZip=&h000E0000
  Shar=&h0020000
  TAR=&h0030000
  WArc=&h00F0000
  XAR=&h00A0000
  Zip=&h0050000
```

## Remarks
Used in to indicate an archive's format. 

|Name|Mode(s)|Comment|
|----|----|-------|
|All|Read/Write|Detect or infer the format.|
|Ar|Read/Write|AR archive.|
|Cabinet|Read only|Microsoft Cab archive.|
|CPIO|Read/Write|CPIO archive|
|Empty|Read/Write|Enables support for treating empty files as empty archives. Because empty files are valid for several different formats, it is not possible to accurately determine a format for an empty file based purely on contents. So empty files are treated by libarchive as a distinct format.|
|ISO9660|Read/Write|ISO-9660 disc image files (and variants, such as Joliet.)|
|LHA|Read only|LHA archive.|
|MTree|Read/Write|MTree directory listing archive.|
|RAR|Read only|RAR4 and RAR5 archives.|
|RAR5|Read only|RAR5 archives only.|
|Raw|Read/Write|A pseudo-archive that allows us to read and write compressed data streams as if they were an archive with a single unnamed entry. The CompressedStream class is an abstraction of the `Raw` archive type.|
|SevenZip|Read/Write|7-Zip archive.|
|Shar|Write only|Shell archive. Such archives are valid Bourne-like Shell scripts which can be executed directly.|
|TAR|Read/Write|Tape archive (and variants, such as USTAR.)|
|WArc|Read only|WArc archive.|
|XAR|Read/Write|Xar archive.|
|Zip|Read/Write|Zip, Zip64, and encrypted Zip archives.|

## See also
* [ArchiveReader.Format](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Format)
* [ArchiveWriter.Format](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Format)