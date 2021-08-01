# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveReader

## Class Declaration
```xojo
 Protected Class ArchiveReader
 Inherits libarchive.Archive
```

## Remarks
This class is the common ancestor for all archive readers. It provides a generic interface for reading any supported archive format; format-specific subclasses provide format-specific features.

## Events
* [GetPassword](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.GetPassword)
* [Progress](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Progress)

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [MoveNext](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.MoveNext)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOptions)

## Protected Methods
These methods are available to subclasses.
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Constructor)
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
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOptions)
* [SkipEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SkipEntryData)

## Properties
* [CanDecryptData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptData)
* [CanDecryptMetaData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptMetaData)
* [CurrentEntry As libarchive.ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CurrentEntry)
* [FilenameEncoding As TextEncoding](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.FilenameEncoding)
* [Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Format)
* [FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.FormatVariant)
* [Handle As Ptr](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Handle)
* [HasEncryptedEntries As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.HasEncryptedEntries)
* [IsOpen As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.IsOpen)
* [LastError As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.LastError)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Password)

## See also
* [libarchive.OpenArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.OpenArchive)
* [libarchive.OpenAsArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.OpenAsArchive)