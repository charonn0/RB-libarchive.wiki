# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Constructor

## Method Signatures
```xojo
 // General purpose constructors
 Sub Constructor(Source As MemoryBlock,  Compressor As libarchive.CompressionType, CompressionLevel As Integer = 6)
 Sub Constructor(Source As BinaryStream, Compressor As libarchive.CompressionType, CompressionLevel As Integer = 6)

 // Constructors available to subclasses
 Protected Sub Constructor(Engine As libarchive.Readers.RawReader, Destination As Writeable)
 Protected Sub Constructor(Engine As libarchive.Writers.RawWriter, Source As Readable)
```

## Parameters
#### `Constructor(MemoryBlock, libarchive.CompressionType, Integer)`
|Name|Type|Comment|
|----|----|-------|
|Source|`MemoryBlock`|A zero-length MemoryBlock to use for output, or a >0 length MemoryBlock to use for input.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|
|CompressionLevel|`Integer`|Optional. The compression level to use (if applicable).|

#### `Constructor(MemoryBlock, libarchive.CompressionType, Integer)`
|Name|Type|Comment|
|----|----|-------|
|Source|`BinaryStream`|A zero-length BinaryStream to use for output, or a >0 length BinaryStream to use for input.|
|Compressor|[CompressionType](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressionType)|The compression filter to use.|
|CompressionLevel|`Integer`|Optional. The compression level to use (if applicable).|

#### `Protected Constructor(libarchive.Readers.RawReader, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Readers.RawReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Readers.RawReader)|An instance of `RawReader` that is ready to receive uncompressed input.|
|Destination|Writeable|The stream to which compressed output will be written.|

#### `Protected Constructor(libarchive.Writers.RawWriter, Readable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Writers.RawWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.RawWriter)|An instance of `RawWriter` that is ready to receive compressed input.|
|Source|Readable|The stream from which compressed bytes are to be read.|

## Remarks
Constructs a CompressedStream from the `Source` MemoryBlock or BinaryStream. If the `Source` as a MemoryBlock has a Size of zero, or as a BinaryStream its `Length` is equal to its `Position`, then compressed data will be written to the `Source`; otherwise, the `Source` will be used as input to be decompressed.


Protected constructors are for advanced users with special cases. If that's not you then you probably want the [CompressedStream.Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Create) and [CompressedStream.Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open) shared methods instead.

To use the protected constructors create a custom subclass of `CompressedStream` and use the [Super](http://docs.xojo.com/Super) keyword (i.e. `Super.Constructor()`). 

## Example
This example creates a CompressedStream from a zero-length MemoryBlock and writes(compresses) as string into it, then it creates a second CompressedStream for reading the compressed string:

```xojo
  Dim data As New MemoryBlock(0)
  Dim stream As New libarchive.CompressedStream(data, libarchive.CompressionType.GZip)
  stream.Write("Hello, world!")
  stream.Close
  stream = New libarchive.CompressedStream(data, libarchive.CompressionType.GZip)
  MsgBox(stream.Read(64))
```
