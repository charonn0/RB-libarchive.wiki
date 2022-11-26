## Remarks
These examples demonstrate how to create zip archives, but any type of archive supported by libarchive can be created using the same interface.

## Basic archiving
This example creates an archive file from a directory tree.
```realbasic
  Dim src As FolderItem = SelectFolder()
  Dim dst As FolderItem = GetSaveFolderItem(ArchiveFileTypes.Zip, src.Name + ".zip")
  Dim writer As libarchive.ArchiveWriter = libarchive.CreateArchive(dst, libarchive.ArchiveType.Zip)
  libarchive.WriteArchive(writer, src)
```

This example creates an archive from a directory tree and writes the output to a `Writeable` object.
```realbasic
  Dim src As FolderItem = SelectFolder()
  Dim dst As FolderItem = GetSaveFolderItem(ArchiveFileTypes.Zip, src.Name + ".zip")
  ' dststream could be any kind of Writeable object
  Dim dststream As BinaryStream = BinaryStream.Create(dst)
  Dim writer As libarchive.ArchiveWriter = libarchive.CreateArchive(dststream, libarchive.ArchiveType.Zip)
  libarchive.WriteArchive(writer, src)
```

This example creates an in-memory archive from a directory tree.
```realbasic
  Dim src As FolderItem = SelectFolder()
  Dim dst As New MemoryBlock(0)
  Dim writer As libarchive.ArchiveWriter = libarchive.CreateArchive(dst, libarchive.ArchiveType.Zip)
  libarchive.WriteArchive(writer, src)
```

## Archive using an `ArchiveWriter` object
This example creates an archive using the `ArchiveWriter` class directly. You can create an `ArchiveWriter` in a file, `Writeable` object, or `MemoryBlock`.

```realbasic
  Dim output As FolderItem = GetSaveFolderItem(ArchiveFileTypes.Zip, "output.zip")
  ' output could be a MemoryBlock or a Writeable object instead of a FolderItem
  Dim writer As libarchive.ArchiveWriter = libarchive.CreateArchive(output, libarchive.ArchiveType.Zip)
  Dim arrayoffiles() As FolderItem ' a list of files to archive, assumed to be populated already
  Dim relativeroot As FolderItem ' the root of the directory tree being archived; used to generate relative paths. Assumed populated
  
  For i As Integer = 0 To UBound(arrayoffiles)
    Dim item As FolderItem = arrayoffiles(i)
    Dim entry As New libarchive.ArchiveEntry(item, relativeroot) ' get metadata for the entry
    Dim bs As BinaryStream = BinaryStream.Open(item) ' get data for the entry
    writer.WriteEntry(entry, bs) ' add the metadata+data to the archive
    bs.Close()
  Next
  
  writer.Close()
```