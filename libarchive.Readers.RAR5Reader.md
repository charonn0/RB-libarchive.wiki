# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Readers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers).RAR5Reader

## Class Declaration
```xojo
 Protected Class RAR5Reader
 Inherits libarchive.Readers.RARReader
```

## Remarks
This class is a specialized subclass of the [RARReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RARReader) class for reading only RAR version 5 archives.

## Events
* [Progress](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Progress)
* [GetPassword](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.GetPassword)

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RAR5Reader.Constructor)
* [MoveNext](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.MoveNext)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOptions)

## Protected Methods
These methods are available to subclasses.
* [Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Open)
* [ReadEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryData)
* [ReadEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryDataBlock)
* [ReadEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryHeader)
* [SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilter)
* [SetFilterName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFilterName)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* [SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormat)
* [SetFormatName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFormatName)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOption)
* [SkipEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SkipEntryData)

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