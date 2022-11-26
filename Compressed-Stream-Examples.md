# Compressed Stream Examples
These examples demonstrate how to use the [CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream) class to read and write compressed streams that aren't part of an archive.

## Compression

### Compress into a file
This example compresses data from memory into a file using GZip (any supported compression type can be used here.)

```realbasic
  Dim outfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
  Dim gzipstream As libarchive.CompressedStream
  
  ' Create the file as a compression stream
  gzipstream = libarchive.CompressedStream.Create(outfile, libarchive.CompressionType.GZip)
  For i As Integer = 0 To 9
    gzipstream.Write("This text will be compressed using gzip!")
  Next
  gzipstream.Close()
```

### Compress into a `MemoryBlock`
This example compresses data in memory using GZip (any supported compression type can be used here.)

```realbasic
  Dim output As New MemoryBlock(0)
  Dim gzipstream As New libarchive.CompressedStream(output, libarchive.CompressionType.GZip)
  For i As Integer = 0 To 9
    gzipstream.Write("This text will be compressed using gzip!")
  Next
  gzipstream.Close()
```

### Compress into a `Writeable` object
This example compresses data from memory into a `Writeable` object using GZip (any supported compression type can be used here.)

```realbasic
  ' outstream could be any kind of Writeable object
  Dim outstream As BinaryStream = BinaryStream.Create(SpecialFolder.Desktop.Child("hello.txt.gz"))
  Dim gzipstream As New libarchive.CompressedStream(outstream, libarchive.CompressionType.GZip)
  For i As Integer = 0 To 9
    gzipstream.Write("This text will be compressed using gzip!")
  Next
  gzipstream.Close()
  outstream.Close()
```

## Decompression

### Decompress into a file
This example decompresses the file from the compression examples into another file using GZip (any supported compression type can be used here.)

```realbasic
  Dim srcfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
  Dim gzipstream As libarchive.CompressedStream = libarchive.CompressedStream.Open(srcfile, libarchive.CompressionType.GZip)
  Dim dstfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt")
  Dim outstream As BinaryStream = BinaryStream.Create(dstfile)
  
  Do Until gzipstream.EOF
    outstream.Write(gzipstream.Read(1024 * 64))
  Loop

  gzipstream.Close()
  outstream.Close
```

### Decompress into memory
This example decompresses the file from the compression examples into a `MemoryBlock` using GZip (any supported compression type can be used here.)

```realbasic
  Dim srcfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
  Dim gzipstream As libarchive.CompressedStream = libarchive.CompressedStream.Open(srcfile, libarchive.CompressionType.GZip)
  Dim output As String

  Do Until gzipstream.EOF
    output = output + gzipstream.Read(1024 * 64)
  Loop

  gzipstream.Close()
```

### Decompress from a `Readable` object
This example decompresses the file from the compression examples using GZip (any supported compression type can be used here.)

```realbasic
  ' srcstream could be any kind of Readable object
  Dim srcstream As BinaryStream = BinaryStream.Open(SpecialFolder.Desktop.Child("hello.txt.gz"))
  Dim gzipstream As libarchive.CompressedStream = libarchive.CompressedStream.Open(srcstream, libarchive.CompressionType.GZip)
  Dim output As String

  Do Until gzipstream.EOF
    output = output + gzipstream.Read(1024 * 64)
  Loop

  gzipstream.Close()
  srcstream.Close()
  
```