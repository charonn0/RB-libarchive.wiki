# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Readers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers).RawReader

## Class Declaration
```xojo
 Protected Class RawReader
 Inherits libarchive.ArchiveReader
```

## Remarks
This class is a specialized subclass of the [ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader) class for reading raw compressed streams.

## Events
* [ExtractProgress](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ExtractProgress)
* [GetPassword](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.GetPassword)

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader.Constructor)
* [MoveNext](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.MoveNext)


## Properties
* [CanDecryptData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptData)
* [CanDecryptMetaData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptMetaData)
* [CurrentEntry As libarchive.ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CurrentEntry)
* [Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Format)
* [FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.FormatVariant)
* [Handle As Ptr](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Handle)
* [HasEncryptedEntries As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.HasEncryptedEntries)
* [IsOpen As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.IsOpen)
* [LastError As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Password)

## See also
* [RawWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter) class
* [CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream) class