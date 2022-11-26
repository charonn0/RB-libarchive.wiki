# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).CompressedStream

## Class Declaration
```realbasic
 Protected Class CompressedStream
 Implements Readable,Writeable
```

## Remarks
A `CompressedStream` is a `BinaryStream` work-alike for reading or writing compressed data streams that are not part of an archive. It can use any compression filter supported by libarchive.

Instances of `CompressedStream` can be created directly from a `BinaryStream` or `MemoryBlock` by passing it to the `Constructor()` method, or from other kinds of objects through the `Open()` and `Create()` shared methods.

This class implements the [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Close)
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Constructor)
* [EOF](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.EOF)
* [Flush](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Flush)
* [Read](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Read)
* [ReadError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.ReadError)
* [Write](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Write)
* [WriteError](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.WriteError)

## Properties
* [IsReadable As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.IsWriteable)
* [LastError As Int32](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.LastError)

## Shared Methods
* [Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Create)
* [Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open)

## See also
* [Compressed stream examples](https://github.com/charonn0/RB-libarchive/wiki/Compressed-Stream-Examples)