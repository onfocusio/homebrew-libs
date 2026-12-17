# Onfocusio Libs

Install homebrew versions of libraries supported by Adagio.

```bash
brew install onfocusio/libs/rocksdb # 11.1.2
```

RocksDB is built from source (no bottle), against the `gflags` and `snappy` of homebrew-core.

## Upgrading from an older version of this tap

Earlier versions of this tap also pinned `gflags` (2.2.2) and `snappy` (1.2.2). Replace them with the
homebrew-core versions:

```bash
brew unpin rocksdb # only if you pinned it; uninstall refuses a pinned formula
brew uninstall onfocusio/libs/rocksdb
brew uninstall --force --ignore-dependencies gflags snappy
brew update
brew install onfocusio/libs/rocksdb
```
