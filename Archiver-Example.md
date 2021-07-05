## Remarks
These examples demonstrate how to create zip archives, but any type of archive supported by libarchive can be created using the same interface.

## Archive to disk
This example creates an archive file from a directory tree.

```xojo
  Dim src As FolderItem = SelectFolder()
  Dim dst As FolderItem = GetSaveFolderItem(ArchiveFileTypes.Zip, src.Name + ".zip")
  libarchive.WriteArchive(libarchive.ArchiveType.Zip, libarchive.CompressionType.All, src, dst)
```

## Archive from a `Readable` object
This example creates an archive using the BinaryStream class to supply file data. We're archiving files from disk here but any kind of BinaryStream could be used.

```xojo
  Dim output As FolderItem = GetSaveFolderItem(ArchiveFileTypes.Zip, "output.zip")
  Dim writer As libarchive.ArchiveWriter = libarchive.CreateArchive(output, libarchive.ArchiveType.Zip, libarchive.CompressionType.All)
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