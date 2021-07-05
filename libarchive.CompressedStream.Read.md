# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Read

## Method Signature
```xojo 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of bytes to read.|
|encoding|TextEncoding|Optional. The encoding of the decompressed data.|

## Return value
The decompressed data. 

## Remarks
This method reads from the compressed stream. 

## See also
* [CompressedStream.EOF](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.EOF)
* [CompressedStream.Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open)
