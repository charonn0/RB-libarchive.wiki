## Remarks
These examples demonstrate how to extract an archive without needing to know exactly what kind of archive it is.

## Extract to disk
This example extracts an archive to a directory.

```xojo
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.All)
  Dim dst As FolderItem = SelectFolder()
  Dim lst() As libarchive.ArchiveEntry = libarchive.ReadArchive(src, dst)
```

## Extract to a `Writeable` object
This example extracts an archive using the BinaryStream class. We're extracting to disk here but any kind of BinaryStream could be used.

```xojo
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.All)
  Dim reader As libarchive.ArchiveReader = libarchive.OpenArchive(src, libarchive.ArchiveType.All, libarchive.CompressionType.All)
  Dim relativeroot As FolderItem = SelectFolder() ' the directory being extracted into.
  Dim extractto As BinaryStream

  Do
    If extractto <> Nil Then extractto.Close()
    Dim entry As libarchive.ArchiveEntry = reader.CurrentEntry ' get metadata
    Dim outputfile As FolderItem = entry.ExtractPath(relativeroot)
    If entry.IsADirectory Then
      outputfile.CreateAsFolder()
      extractto = Nil
    Else
      extractto = BinaryStream.Create(outputfile)
    End If
  Loop Until Not reader.MoveNext(extractto) ' get data

  reader.Close()
```