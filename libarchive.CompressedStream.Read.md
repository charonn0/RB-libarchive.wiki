# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[CompressedStream](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream).Read

## Method Signature
```realbasic 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of bytes to read.|
|encoding|TextEncoding|Optional. The encoding of the decompressed data.|

## Return value
The decompressed data. 

## Remarks
Reads compressed bytes from the stream and returns **at most** `Count` decompressed bytes.

## See also
* [CompressedStream.EOF](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.EOF)
* [CompressedStream.Open](https://github.com/charonn0/RB-libarchive/wiki/libarchive.CompressedStream.Open)
