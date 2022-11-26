# [libarchive](https://github.com/charonn0/RB-libarchive/wiki/libarchive).[Writers](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers).[ZipWriter](https://github.com/charonn0/RB-libarchive/wiki/libarchive.Writers.ZipWriter).Compressed

## Property declaration
```realbasic
 Dim Compressed As Boolean
```

## Remarks
Controls whether deflate compression will be used. Defaults to `True`. When set to `False` no compression is used (store only). Must be set *before* any entries are added to the archive.