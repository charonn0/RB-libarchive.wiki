# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Constructor

## Method Signatures
```xojo
 Protected Sub Constructor(Engine As libarchive.Readers.RawReader, Destination As Writeable)
 Protected Sub Constructor(Engine As libarchive.Writers.RawWriter, Source As Readable)
```
## Parameters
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
Constructs a CompressedStream from `Engine` and `Source`/`Destination` parameters. 

Protected constructors are for advanced users with special cases. If that's not you then you probably want the [CompressedStream.Create](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Create) and [CompressedStream.Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open) shared methods instead.

To use the protected constructors create a custom subclass of `CompressedStream` and use the [Super](http://docs.xojo.com/Super) keyword (i.e. `Super.Constructor()`). 
