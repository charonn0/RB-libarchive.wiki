# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Create

## Method Signatures
```realbasic
 Shared Function Create(Output As FolderItem, Compressor As libarchive.CompressionType, CompressionLevel As UInt32 = 6) As libarchive.CompressedStream
 Shared Function Create(Output As Writeable,  Compressor As libarchive.CompressionType, CompressionLevel As UInt32 = 6) As libarchive.CompressedStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Output|`FolderItem` or `Writeable`|Compressed output will be written to this object.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|
|CompressionLevel|UInt32|Optional. The compression level to apply.|

## Return value
A new instance of CompressedStream, or Nil on error

## Remarks
Creates a new compressed stream for writing. Compressed data will be written to the `Output` file or stream.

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
* [CompressedStream.Write](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Write)
* [CompressedStream.Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open)

