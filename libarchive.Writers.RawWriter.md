# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).RawWriter

## Class Declaration
```xojo
 Protected Class RawWriter
 Inherits libarchive.ArchiveWriter
```

## Remarks
This class is a specialized subclass of the [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter) class for writing compressed streams.

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter.Constructor)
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
* [Encryption As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Encryption)
* [Format As ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Format)
* [Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.Password)

## See also
* [RawReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader) class
* [CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream) class