# Architecture

beam is structured as a pipeline of concurrent components communicating through channels and atomic counters.

## Engine Pipeline

```
[Scanner goroutine pool]
        │  chan FileTask (buffered, size = 2 × workers)
        ▼
[Batcher]  (beam:// only — coalesces small files into batch RPCs)
        │
        ▼
[Worker goroutine pool]  ──→  [Stats Collector]  ──→  [UI renderer]
        │
        ▼  (if --verify)
[Verify goroutine pool]
```

### Scanner

The scanner walks source directories using a pool of goroutines. As soon as a file is discovered, it's emitted as a `FileTask` on a buffered channel — copying begins before the full directory tree is walked. This is a significant improvement over rsync, which builds the complete file list before transferring.

For beam protocol destinations, the scanner pre-walks the destination via a streaming `Walk` RPC and builds a `DstIndex` map. This allows O(1) skip detection (mtime + size match) without per-file `Stat` RPCs, eliminating a major source of network latency for incremental transfers.

### Workers

Workers consume `FileTask` values from the channel. Each worker:

1. Writes to a temp file (`<dest>.<uuid>.beam-tmp`) in the same directory as the destination
2. Uses the fastest available copy method (see Platform Fast Paths below)
3. On success: `rename(2)` the temp file to the final path (atomic)
4. On failure: unlink the temp file

Default worker count: `min(runtime.NumCPU() * 2, 32)`. Adjustable via `--workers` or `+`/`-` in TUI mode.

Files above the chunk threshold (default 256 MB) are split and transferred by multiple workers concurrently.

### Verify

When `--verify` is set, a post-copy verification pass computes BLAKE3 checksums of source and destination files and compares them. This runs as a separate goroutine pool after copying.

### Delete

When `--delete` is set, a deletion pass runs after copying completes. It walks the destination tree and removes any file not present in the source. Filter rules are respected — excluded files are not deleted.

## Platform Fast Paths

beam uses OS-specific syscalls to minimize data movement:

### Linux (priority order)

1. **`copy_file_range(2)`** — same-filesystem copies handled entirely in kernel, zero userspace data movement. Falls through on `EXDEV` (cross-device).
2. **`sendfile(2)`** — cross-device kernel copy, still avoids double-copy through userspace.
3. **`io_uring`** — batch async I/O for high-IOPS small-file workloads. Gated behind `--iouring` flag and runtime kernel version check (requires 5.1+).
4. **Fallback** — `read`/`write` loop with 1 MB aligned buffer.

### macOS (priority order)

1. **`clonefile(2)`** — APFS copy-on-write, instantaneous for local same-volume copies. Falls through on non-APFS (`ENOTSUP`).
2. **Fallback** — `read`/`write` with 1 MB buffer.

### All Platforms

- **Sparse files** — detected via `SEEK_DATA`/`SEEK_HOLE` before copying; hole structure is reproduced on the destination.
- **Hardlinks** — tracked by `(dev, ino)` pairs; hardlink graphs are reproduced rather than duplicating data.
- **Metadata** — mtime, permissions, xattrs, and ACLs are preserved in archive mode.

## Transport Abstraction

All file operations go through two interfaces:

```go
type ReadEndpoint interface {
    Walk(ctx context.Context, root string, fn WalkFunc) error
    Open(ctx context.Context, path string) (io.ReadCloser, error)
    Stat(ctx context.Context, path string) (FileEntry, error)
    // + delta and hash operations
}

type WriteEndpoint interface {
    Create(ctx context.Context, path string) (io.WriteCloser, error)
    Stat(ctx context.Context, path string) (FileEntry, error)
    Remove(ctx context.Context, path string) error
    // + delta and hash operations
}
```

Three implementations exist:

| Implementation | Transport | Use case |
|----------------|-----------|----------|
| `LocalReadEndpoint` / `LocalWriteEndpoint` | Direct filesystem | Local copies |
| `SFTPReadEndpoint` / `SFTPWriteEndpoint` | SSH/SFTP | `user@host:path` remote paths |
| `BeamReadEndpoint` / `BeamWriteEndpoint` | Beam protocol | `beam://` URLs |

## Stats Collector

The `Collector` struct uses `sync/atomic` operations exclusively on the hot path — no mutexes during file transfers:

- `BytesCopied`, `BytesTotal`, `FilesDone`, `FilesTotal`, `FilesSkipped`, `FilesErrored` — all `atomic.Int64`
- A background goroutine samples `BytesCopied` once per second, computes the delta, and writes to a 60-sample ring buffer
- The UI reads from the ring buffer to render sparklines and current throughput

## Protocol Wire Format

The beam protocol uses [msgpack](https://msgpack.org/) via `tinylib/msgp` (code-generated, zero-alloc):

- All messages use **map encoding** (string keys, not positional arrays) for backward compatibility
- New fields must be additive with zero-value defaults
- Old clients ignore unknown fields
- Fields are never removed or renamed

The protocol runs over a **stream multiplexer** on a single TLS connection, allowing multiple concurrent file transfers without head-of-line blocking.

### Authentication

- **TLS** — all connections are encrypted (self-signed cert by default, or user-provided)
- **Bearer token** — pre-shared token passed in the handshake, validated before any file operations

### Capabilities

The handshake includes capability signaling:

- `NativeHash` — server can compute BLAKE3 hashes server-side (avoids transferring file data for verification)
- `DeltaTransfer` — server supports ComputeSignature/MatchBlocks/ApplyDelta RPCs for server-side delta operations
- `BatchWrite` — server supports `WriteFileBatchReq` for bundling multiple small files into a single RPC

### Path Translation

Beam endpoints translate between client-relative and server-relative paths using a `pathPrefix` derived from the daemon root (returned during handshake) and the user-specified path. For example, if the daemon serves `/` and the user connects to `beam://host/home/thudd/data`, the path prefix is `home/thudd/data`. All client-side relative paths are prefixed before sending to the server, and server responses are stripped back to client-relative paths.

## Event System

The engine emits events through a buffered channel (`chan event.Event`, size 256) that the UI consumes:

- `FileStart` — worker began copying a file
- `FileProgress` — periodic byte count update
- `FileDone` — file completed successfully
- `FileSkipped` — file skipped (unchanged)
- `FileError` — file failed
- `ScanDone` — scanner finished walking the tree

The inline UI and TUI both implement the `Presenter` interface, consuming events and rendering output.
