# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).ReadEntryDataBlock

## Method Signatures
```realbasic
 Protected Function ReadEntryDataBlock(ByRef Block As MemoryBlock, ByRef Offset As UInt64) As UInt32
 Protected Function ReadEntryDataBlock(Count As UInt32) As MemoryBlock
```

## Parameters
### `ReadEntryDataBlock(ByRef MemoryBlock, ByRef UInt64)`
This version reads bytes from the archive and updates the Block parameter to point to the buffer containing the resulting data. The size of the buffer is returned. This awkward arrangement minimizes the need to copy the potentially large buffer. This method will not raise the Progress() event. The Offset parameter will be updated to reflect the offset within the output file at which the data should be written. Usually this will be equal to the number of bytes read so far, but in certain cases (e.g. sparse files) it won't be.
|Name|Type|Comment|
|----|----|-------|
|Block|`MemoryBlock`|A MemoryBlock reference that will be updated to point to the data block.|
|Offset|`UInt64`|A `UInt64` reference that will be updated to reflect the file offset of the block.|
----
### `ReadEntryDataBlock(UInt32)`
This version reads the requested number of bytes from the archive and copies them into a new MemoryBlock, which is then returned. This method will not raise the Progress() event. 
|Name|Type|Comment|
|----|----|-------|
|Count|`UInt32`|The number of bytes to read from the entry.|

## Return value
The version that accepts a MemoryBlock reference returns the length of the block.

The version that accepts a count of bytes returns a MemoryBlock containing up to the requested number of bytes.

## Remarks
Reads bytes from the archive into memory.

## See also
* [ArchiveReader.ReadEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.ReadEntryData)
* [ArchiveReader.SkipEntryData](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.SkipEntryData)