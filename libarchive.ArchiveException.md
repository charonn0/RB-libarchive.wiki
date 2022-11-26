# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).ArchiveException

## Class Declaration
```realbasic
 Protected Class libarchive.ArchiveException
 Inherits RuntimeException
```

## Remarks
This exception type will be raised if a required libarchive function call returns an error code. The `ErrorNumber` and `Message` properties will contain the error code and a message for that code, respectively. In addition to libarchive's error numbers, several additional error numbers might be encountered which originate from the wrapper.

|Name|Number|Comment|
|----|------|-------|
|ARCHIVE_EOF|`1`|End-of-File indication. This is typically not an error unless encountered unexpectedly.|
|ARCHIVE_OK|`0`|No error.|
|ARCHIVE_RETRY|`-10`|Transient error that may be resolved by repeating the operation.|
|ARCHIVE_WARN|`-20`|Possible error.|
|ARCHIVE_FAILED|`-25`|Non-fatal error.|
|ARCHIVE_FATAL|`-30`|Fatal error.|
|ERR_UNSUPPORTED_COMPRESSION|`-100`|Unknown or unsupported compression filter.|
|ERR_READ_ONLY_FORMAT|`-101`|libarchive cannot generate this archive format.|
|ERR_INIT_FAILED|`-102`|Unable to initialize an archive handle.|
|ERR_TOO_LATE|`-103`|An invalid sequence of operations was performed.|
|ERR_TOO_EARLY|`-104`|An invalid sequence of operations was performed.|
|ERR_SIZE_REQUIRED|`-105`|The operation cannot be performed on a memory block of unknown size.|
|ERR_INVALID_OPERATION|`-106`|A contradictory sequence of operations was performed.|
|ERR_WRITE_ONLY_FORMAT|`-107`|libarchive cannot read this archive format.|
|ERR_INCONCEIVABLE|`-108`|A pure virtual function was called.|

## Methods
* [Constructor](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveException.Constructor)
