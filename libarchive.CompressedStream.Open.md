# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Open

## Method Signatures
```realbasic 
 Shared Function Open(Input As FolderItem, Compressor As libarchive.CompressionType) As libarchive.CompressedStream
 Shared Function Open(Input As Readable,   Compressor As libarchive.CompressionType) As libarchive.CompressedStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Input|`FolderItem` or `Readable`|The existing compressed stream to open.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|

## Return value
A new instance of CompressedStream, or Nil on error

## Remarks
Opens an existing compressed file or stream for decompression.

## Example
This example demonstrates how to use the `CompressedStream.Open` and `CompressedStream.Create` shared methods to read and write a gzip-compressed text file on the user's desktop.

```realbasic
  Dim outfile As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
  Dim gzipstream As libarchive.CompressedStream
  
  ' Create the file as a compression stream
  gzipstream = libarchive.CompressedStream.Create(outfile, libarchive.CompressionType.GZip)
  For i As Integer = 0 To 9
    gzipstream.Write("This text will be compressed using gzip!")
  Next
  gzipstream.Close()
  
  ' Open the file as a decompression stream
  gzipstream = libarchive.CompressedStream.Open(outfile, libarchive.CompressionType.GZip)
  Dim s As String
  Do Until gzipstream.EOF
    s = s + gzipstream.Read(1024 * 64)
  Loop
  gzipstream.Close()
  
  MsgBox(s)
  ```

## See also
* [CompressedStream.Read](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Read)
* [CompressedStream.Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Create)
