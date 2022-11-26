## Remarks
These examples demonstrate how to extract an archive without needing to know exactly what kind of archive it is.

## Basic extraction
This example extracts an archive file to a directory.

```realbasic
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.All) ' the archive file to extract
  Dim dst As FolderItem = SelectFolder() ' the folder to extract into
  Dim lst() As libarchive.ArchiveEntry = libarchive.ReadArchive(src, dst)
```

This example extracts an archive from memory to a directory.

```realbasic
  Dim archivedata As MemoryBlock ' assumed to already contain the archive data
  Dim dst As FolderItem = SelectFolder() ' the folder to extract into
  Dim reader As libarchive.ArchiveReader = libarchive.OpenArchive(archivedata, libarchive.ArchiveType.All)
  Dim lst() As libarchive.ArchiveEntry = libarchive.ReadArchive(reader, dst)
```

This example extracts an archive from a `Readable` object to a directory.

```realbasic
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.All) ' the archive file to extract
  Dim dst As FolderItem = SelectFolder() ' the folder to extract into
  ' srcstream could be any kind of Readable object
  Dim srcstream As BinaryStream = BinaryStream.Open(src)
  Dim reader As libarchive.ArchiveReader = libarchive.OpenArchive(srcstream, libarchive.ArchiveType.All)
  Dim lst() As libarchive.ArchiveEntry = libarchive.ReadArchive(reader, dst)
  srcstream.Close()
```

## Extract using an `ArchiveReader` object
This example extracts an archive using the `ArchiveReader` class directly. You can create an `ArchiveReader` from any file, `Readable` object, or `MemoryBlock` that contains archive data.

```realbasic
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.All) ' the archive to extract
  ' src could be a MemoryBlock or a Readable object instead of a FolderItem
  Dim reader As libarchive.ArchiveReader = libarchive.OpenArchive(src, libarchive.ArchiveType.All)
  Dim relativeroot As FolderItem = SelectFolder() ' the directory being extracted into.
  Dim extractto As BinaryStream
  
  Do
    If extractto <> Nil Then extractto.Close()
    Dim entry As libarchive.ArchiveEntry = reader.CurrentEntry ' get metadata
    Dim outputfile As FolderItem = entry.ExtractPath(relativeroot, True) ' create output path
    If entry.IsADirectory Then
      outputfile.CreateAsFolder()
      extractto = Nil
    Else
      extractto = BinaryStream.Create(outputfile)
    End If
  Loop Until Not reader.MoveNext(extractto) ' get data
  If extractto <> Nil Then extractto.Close()
  reader.Close()
```

## Extract an encrypted zip archive
This example sets the decryption password on an instance of `ArchiveReader` before extraction:
```realbasic
  Dim src As FolderItem = GetOpenFolderItem(ArchiveFileTypes.Zip) ' the archive file to extract
  Dim dst As FolderItem = SelectFolder() ' the folder to extract into
  Dim zip As libarchive.ArchiveReader = libarchive.OpenArchive(src, libarchive.ArchiveType.Zip)
  zip.Password = "seekrit"
  Dim lst() As libarchive.ArchiveEntry = libarchive.ReadArchive(zip, dst)
```