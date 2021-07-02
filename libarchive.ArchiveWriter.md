# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveWriter

## Class Declaration
```xojo
 Protected Class ArchiveWriter
 Inherits libarchive.Archive
```

## Remarks
This class is the common ancestor for all archive writers. It provides a generic interface for writing any supported archive format; format-specific subclasses provide format-specific features.

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Constructor)
* [CreateFile](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CreateFile)
* [CreateMemory](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CreateMemory)
* [SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilter)
* [SetFilterName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFilterName)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormat)
* [SetFormatName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFormatName)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)
* [WriteEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntry)
* [WriteEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryDataBlock)
* [WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished)
* [WriteEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryHeader)


## Properties
* [CompressionLevel As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CompressionLevel)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Password)
