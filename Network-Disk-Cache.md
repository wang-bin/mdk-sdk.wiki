# Disk Cache

Disk cache stores downloaded media bytes on local disk so later reads of the same URL can avoid network I/O. It is transparent to playback: when enabled, eligible media URLs are wrapped automatically; if cache setup fails, playback continues through the original IO.

## Features

- **Transparent caching** — enable once via global options; no per-media API required for normal playback.
- **Byte-range cache** — only ranges that have been read are stored; seeking and partial downloads work without requiring a full file.
- **Shared across instances** — multiple players or processes can reuse the same on-disk cache for the same URL.
- **Safe fallback** — live streams (unknown size), write mode, or cache errors do not break playback; the source IO is used as usual.
- **Idle expiry** — optional automatic removal of caches that have not been accessed for a configured time.
- **Protocol filter** — only selected URL protocols are cached (default: `http`, `https`).

## Enable

Set the global option before opening media:

```cpp
SetGlobalOption("cache.disk.io", 1);
```

C API:

```c
MDK_setGlobalOptionInt32("cache.disk.io", 1);
```

With the option enabled, opening an eligible URL (for example `https://example.com/video.mp4`) uses disk cache automatically.

You can also open a URL with an explicit `diskcache:` prefix:

```text
diskcache:https://example.com/video.mp4
```

## Options

All options are global (`SetGlobalOption` / `MDK_setGlobalOption*`).

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `cache.disk.io` | bool / int | `0` (off) | Enable disk cache for eligible protocols. |
| `cache.disk.io.dir` | string | `$AppCacheDir/mdk/io` | Root directory for cache files. |
| `cache.disk.io.protocols` | string | `http,https` | Comma-separated list of protocols that may use disk cache. |
| `cache.disk.io.expire` | int (seconds) | `-1` | Remove a cache entry if it has not been accessed for this many seconds. `< 0` means never expire. |
| `cache.disk.io.trunk` | int (bytes) | `262144` (256 KiB) | How often cached progress is flushed to disk metadata. Larger values mean fewer metadata writes. |

### Examples

Custom cache directory:

```cpp
SetGlobalOption("cache.disk.io", 1);
SetGlobalOption("cache.disk.io.dir", "/var/cache/mdk/io");
```

Cache HTTP(S) and another protocol:

```cpp
SetGlobalOption("cache.disk.io", 1);
SetGlobalOption("cache.disk.io.protocols", "http,https,ftp");
```

Expire unused entries after 7 days:

```cpp
SetGlobalOption("cache.disk.io", 1);
SetGlobalOption("cache.disk.io.expire", 7 * 24 * 3600);
```

## Behavior notes

- **Read-only media** — disk cache is used for reading. Writing through the same IO path does not populate the cache.
- **Known size required** — sources with unknown size (typical live streams such as HTTP-FLV) skip disk cache for that session.
- **Query strings ignored for identity** — cache location is based on the URL without `?` / `#` query or fragment, so the same path with different query parameters shares one cache entry.
- **Seekable when cached** — once a cache file is available, seeking can use cached ranges even when the network path would otherwise be limited.
- **Manual cleanup** — delete files under `cache.disk.io.dir` to clear the cache; expired entries are also removed when a matching URL is opened again (if expiry is enabled).

## Related

- Demuxer / packet-range prefetch is separate; see [Cache.md](Cache.md).
- Internal design: [DiskCacheIO.md](DiskCacheIO.md).
