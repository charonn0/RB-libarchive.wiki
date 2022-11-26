# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).RawWriter

## Class Declaration
```realbasic
 Protected Class RawWriter
 Inherits libarchive.ArchiveWriter
```

## Remarks
This class is a specialized subclass of the [ArchiveWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter) class for writing compressed streams.

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter.Constructor)
* [SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFilterOption)
* [SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetFormatOption)
* [SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOption)
* [SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.SetOptions)
* [WriteEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntry)
* [WriteEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter.WriteEntryDataBlock)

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
* [WriteEntryFinished](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryFinished)
* [WriteEntryHeader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.WriteEntryHeader)

## Properties
* [CompressionLevel As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveWriter.CompressionLevel)
* [Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Format)
* [FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.FormatVariant)

## See also
* [RawReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader) class
* [CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream) class