# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).SevenZipWriter

## Class Declaration
```realbasic
 Protected Class SevenZipWriter
 Inherits libarchive.ArchiveWriter
```

## Remarks
This class is a specialized subclass of the [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter) class for writing `.7z` archives.

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.SevenZipWriter.Constructor)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)
* [WriteEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntry)

## Protected Methods
These methods are available to subclasses.
* [Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Create)
* [SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilter)
* [SetFilterName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFilterName)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormat)
* [SetFormatName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFormatName)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [WriteEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryDataBlock)
* [WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished)
* [WriteEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryHeader)


## Properties
* [CompressionAlgorithm As SevenZipWriter.AlgorithmType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.SevenZipWriter.CompressionAlgorithm)
* [CompressionLevel As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CompressionLevel)
* [Encryption As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Encryption)
* [Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Format)
* [FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.FormatVariant)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Password)
