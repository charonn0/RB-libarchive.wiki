# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveWriter

## Class Declaration
```realbasic
 Protected Class ArchiveWriter
 Inherits libarchive.Archive
```

## Remarks
This class is the common ancestor for all archive writers. It provides a generic interface for writing any supported archive format; format-specific subclasses provide format-specific features.

## Events
* [Progress](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Progress)

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)
* [WriteEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntry)

## Protected methods
These methods are available to subclasses.
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Constructor)
* [Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Create)
* [SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilter)
* [SetFilterName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFilterName)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormat)
* [SetFormatName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFormatName)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)
* [WriteEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryDataBlock)
* [WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished)
* [WriteEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryHeader)

## Properties
* [CompressionLevel As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CompressionLevel)
* [Encryption As EncryptionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Encryption)
* [FilenameEncoding As TextEncoding](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.FilenameEncoding)
* [Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Format)
* [FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.FormatVariant)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Password)

## See also
* [libarchive.CreateArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateArchive)
* [libarchive.CreateAsArchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CreateAsArchive)
