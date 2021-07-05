# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveReader

## Class Declaration
```xojo
 Protected Class ArchiveReader
 Inherits libarchive.Archive
```

## Remarks
This class is the common ancestor for all archive readers. It provides a generic interface for reading any supported archive format; format-specific subclasses provide format-specific features.

## Events
* [ExtractProgress](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ExtractProgress)
* [GetPassword](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.GetPassword)

## Methods
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.Close)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Constructor)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[MoveNext](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.MoveNext)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Constructor)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/red.png" width=16 height=16 title="Private visibility" />[OpenFile](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.OpenFile)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/red.png" width=16 height=16 title="Private visibility" />[OpenMemory](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.OpenMemory)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/red.png" width=16 height=16 title="Private visibility" />[OpenStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.OpenStream)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[ReadEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryData)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[ReadEntryDataBlock](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryDataBlock)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFilter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilter)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFilterName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFilterName)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFilterOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFilterOption)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFormat](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormat)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFormatName](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Archive.SetFormatName)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetFormatOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetFormatOption)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetOption](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOption)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SetOptions](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SetOptions)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/yellow.png" width=16 height=16 title="Protected visibility" />[SkipEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SkipEntryData)


## Properties
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[CanDecryptData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptData)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[CanDecryptMetaData As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CanDecryptMetaData)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[CurrentEntry As libarchive.ArchiveEntry](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.CurrentEntry)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[Format As libarchive.ArchiveType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Format)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[FormatVariant As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.FormatVariant)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[HasEncryptedEntries As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.HasEncryptedEntries)
* <img src="https://github.com/charonn0/RB-libarchive/wiki/blue.png" width=16 height=16 title="Public visibility" />[Password As String](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Password)
