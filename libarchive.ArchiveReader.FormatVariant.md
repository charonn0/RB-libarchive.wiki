# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[ArchiveReader](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader).FormatVariant

## Property declaration
```xojo
 Dim FormatVariant As Int32
```

## Remarks
Returns an Int32 corresponding to one of the `libarchive.ARCHIVE_FORMAT_*` constants to indicate the format variant of the archive. For example, `ARCHIVE_FORMAT_TAR_USTAR` is the USTAR variant of the TAR format while `ARCHIVE_FORMAT_TAR_GNUTAR` is the GNU variant. The variant may vary between entries in the same archive. 

## See also
* [ArchiveReader.Format](https://github.com/charonn0/RB-libarchive/wiki/libarchive.ArchiveReader.Format) property