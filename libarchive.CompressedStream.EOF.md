# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).EOF

## Method Signature
```realbasic 
 Function EOF() As Boolean
```

## Return value
Returns `True` if the compressed stream has no more data. If the stream is not opened for reading/decompression then this method will always return `False`.

## See also
* [CompressedStream.Read](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Read)