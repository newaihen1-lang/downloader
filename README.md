<div align="center">

# Downloader: Asynchronous Multipart Download Engine — Developer Library

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://newaihen1-lang.github.io/downloader/)

[![channel](https://img.shields.io/badge/channel-maintained-2ea44f?style=plastic&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-passing-2ea44f?style=plastic&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/ps-5%2B-ec4899?style=plastic&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/lic-bsl--1.0-f472b6?style=plastic&labelColor=0d1117)]()

</div>

---

Downloader is an asynchronous multipart download library for.NET that splits files into configurable chunks and writes them in parallel, exposing real-time progress through typed events for both the whole transfer and each individual chunk. It runs on Windows, Linux, and macOS across current.NET releases, resolving remote file names, sizes, and range support without transferring the payload first. Configuration is expressed through a `DownloadConfiguration` object, and the fluent `DownloadBuilder` API collapses setup into a short chain of calls. Downloads always stage to a temporary file that is renamed on completion, and package metadata can be embedded in that file to resume automatically after an interruption.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

Single fluent entry point via `DownloadBuilder` for composing requests without boilerplate.
- Fully asynchronous, non-blocking transfers that integrate cleanly with `async`/`await` and `Task`-based pipelines.
- Multipart downloads split a single file into configurable segments (`ChunkCount`) with optional parallel execution (`ParallelDownload`, `ParallelCount`).
- Real-time progress reporting at both the aggregate level (`DownloadProgressChanged`) and per-segment level (`ChunkDownloadProgressChanged`).
- Deterministic completion signaling through `DownloadFileCompleted`, with explicit `Error` and `Cancelled` flags instead of relying on thrown exceptions.
- Manual pause/resume by serializing and restoring the `DownloadPackage` state object, plus optional automatic resume that embeds metadata inside the temporary file.
- Pre-allocated file sizing before transfer begins, keeping disk usage predictable and avoiding mid-download reallocation.
- Direct parallel writes into a single destination file — no per-segment scratch files to merge or clean up.
- Configurable temporary extension (default `.download`) with atomic rename to the final filename on success.
- Byte-range retrieval for extracting a specific slice of a large remote resource.
- Metadata resolution without payload transfer (`RemoteFileResolver`) for name, length, and range capability.
- Stream-oriented output, including `MemoryStream` destinations and live streaming for progressive consumption during transfer.
- Dynamic throughput control via `MaximumBytesPerSecond`, plus bounded memory buffering through `MaximumMemoryBufferBytes`.
- Retry policy per segment via `MaxTryAgainOnFailure`, with dedicated `BlockTimeout` and `HttpClientTimeout` knobs.
- Pluggable `HttpClient` / `HttpMessageHandler` injection for custom factories, delegating handlers, and caching layers.
- Minimal dependency surface — `Microsoft.Extensions.Logging.Abstractions` is the sole external package.
- Cross-platform execution across Windows, Linux, and macOS on modern.NET runtimes.

## Quick Start

Configure a `DownloadConfiguration` with your chunk and parallelism settings, instantiate `DownloadService`, and await a single call:

```csharp
using Downloader;

var configuration = new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true,
ParallelCount = 4,
MaximumBytesPerSecond = 0, // 0 = no cap
MaxTryAgainOnFailure = 5,
EnableAutoResumeDownload = true,
MaximumMemoryBufferBytes = 50 * 1024 * 1024,
CheckDiskSizeBeforeDownload = true
};

var downloader = new DownloadService(configuration);
```

Subscribe to progress before starting. `DownloadProgressChanged` fires in order with aggregated byte counts; `DownloadFileCompleted` is where you must check the outcome, since `StartAsync`/`DownloadFileTaskAsync` complete normally even when the download fails or is cancelled:

```csharp
downloader.DownloadStarted += (_, e) =>
Console.WriteLine($"Started: {e.FileName} ({e.TotalBytesToReceive} bytes)");

downloader.DownloadProgressChanged += (_, e) =>
Console.WriteLine($"{e.ProgressPercentage:F1}% @ {e.BytesPerSecondSpeed:F0} B/s");

downloader.DownloadFileCompleted += (_, e) =>
{
if (e.Cancelled) Console.WriteLine("Stopped.");
else if (e.Error is not null) Console.WriteLine($"Failed: {e.Error.Message}");
else Console.WriteLine("Completed.");
};
```

Start the transfer:

```csharp
await downloader.DownloadFileTaskAsync(
"https://example.com/archive.zip",
@"C:\temp\archive.zip");
```

The same instance also accepts a `DirectoryInfo` as the destination; the filename is resolved from `Content-Disposition` (including `filename*=`) or the request URL, sanitized to the final path segment. For manual control, call `Pause()` / `Resume()` or pass a `CancellationToken`. For single-line setups, the fluent builder wraps configuration and execution:

```csharp
await DownloadBuilder
.New()
.WithUrl("https://example.com/archive.zip")
.WithDirectory(@"C:\temp")
.WithChunkCount(8)
.Build()
.StartAsync();
```

For a broader configuration surface — live streaming, byte-range requests, custom `HttpClient` injection, existence policies, and serialization of the `DownloadPackage` — continue to the API Reference and Examples.

## API Reference

# API Reference

The primary entry points are `DownloadService` and `DownloadBuilder`. All public members are async and preserve event ordering guarantees described below.

## `DownloadService`

```csharp
var downloader = new DownloadService(DownloadConfiguration? configuration = null);
```

### Core Methods

| Signature | Description |
|-|-|
| `Task DownloadFileTaskAsync(string url, string filePath, CancellationToken token = default)` | Downloads `url` to `filePath`. Returns when the operation settles; inspect `DownloadFileCompleted` for outcome. |
| `Task DownloadFileTaskAsync(string url, DirectoryInfo directory, CancellationToken token = default)` | Resolves the filename from `Content-Disposition` (preferring `filename*`) or the URL path, then downloads into `directory`. |
| `Task<Stream> DownloadFileTaskAsync(string url, Stream destinationStream, CancellationToken token = default)` | Streams into a caller-supplied stream. Useful for `MemoryStream` targets. |
| `Task<Stream> DownloadFileTaskAsync(string url, CancellationToken token = default)` | Returns a stream over the completed payload. |
| `void Pause()` | Requests an asynchronous pause. Does not raise `DownloadFileCompleted`. |
| `void Resume()` | Resumes a paused operation using the current `DownloadPackage`. |
| `Task StartAsync(CancellationToken token = default)` | Starts a download configured through the fluent builder. |
| `Task<RemoteFileInfo> GetFileInfoAsync(string url)` | Resolves name, size, and range support without fetching the body. |

### Properties

| Property | Type | Notes |
|-|-|-|
| `Package` | `DownloadPackage` | Live state object; inspect `Status` (`None`, `Running`, `Paused`, `Stopped`, `Completed`, `Failed`). |
| `IsBusy` | `bool` | True while chunks are actively transferring. |
| `IsPaused` | `bool` | Reflects the pause state. |

### Events

```csharp
public event EventHandler<DownloadStartedEventArgs>? DownloadStarted;
public event EventHandler<DownloadProgressChangedEventArgs>? DownloadProgressChanged;
public event EventHandler<DownloadProgressChangedEventArgs>? ChunkDownloadProgressChanged;
public event EventHandler<AsyncCompletedEventArgs>? DownloadFileCompleted;
```

- `DownloadStarted` fires once per operation; `e.FileName` and `e.TotalBytesToReceive` are populated when the server exposes them.
- `ChunkDownloadProgressChanged` fires per chunk on that chunk's thread. Handlers must be thread-safe when `ParallelDownload = true`.
- `DownloadProgressChanged` is serialized: `OnNext`-style consumers never observe concurrent deliveries. Slow handlers cause updates to coalesce; `ProgressedByteSize` is the summed delta since the prior callback.
- `DownloadFileCompleted` carries the terminal state. Success is `e.Cancelled == false && e.Error == null`. Cancellation by the caller or `FileExistPolicy.IgnoreDownload` sets `e.Cancelled`. All other failures surface through `e.Error`, including `IncompleteDownloadException` when the server truncates the stream.

`DownloadFileTaskAsync` and `StartAsync` complete without throwing on failure. Always bind `DownloadFileCompleted` and check `e.Error`.

## `DownloadConfiguration`

Options are grouped by role. Defaults shown where meaningful.

### Segmentation

| Option | Default | Purpose |
|-|-|-|
| `ChunkCount` | `1` | Number of byte ranges. Higher values increase parallel potential. |
| `ParallelDownload` | `false` | Enables concurrent chunk transfer. |
| `ParallelCount` | equals `ChunkCount` | Cap on simultaneous chunk connections. |
| `MinimumSizeOfChunking` | `512` | Files smaller than this are not split. |
| `MinimumChunkSize` | `0` (unbounded) | Floor per chunk size. |

### Throughput and Buffers

| Option | Default | Purpose |
|-|-|-|
| `MaximumBytesPerSecond` | `0` (unlimited) | Global rate cap in bytes per second. |
| `BufferBlockSize` | `1024` | Read unit from the network. |
| `MaximumMemoryBufferBytes` | `0` (unlimited) | Threshold that triggers a flush of buffered bytes. |
| `BlockTimeout` | `5000` | Milliseconds per stream read. |
| `HttpClientTimeout` | `100000` | Milliseconds per HTTP request. |

### Resilience

| Option | Default | Purpose |
|-|-|-|
| `MaxTryAgainOnFailure` | `int.MaxValue` | Per-chunk retry budget. |
| `CheckDiskSizeBeforeDownload` | `false` | Fails early when free space is insufficient. |
| `ClearPackageOnCompletionWithFailure` | `false` | Clears chunk data on terminal failure. |
| `EnableAutoResumeDownload` | `false` | Embeds metadata in the temporary file for zero-code resumption. |

### Files and Streaming

| Option | Default | Purpose |
|-|-|-|
| `DownloadFileExtension` | `.download` | Temporary suffix; renamed to the final name on success. |
| `FileExistPolicy` | `Delete` | `Delete`, `Overwrite`, `Ignore`, `IgnoreDownload`, or `Throw`. |
| `EnableLiveStreaming` | `false` | Forces single-chunk, in-order delivery of every block via `ReceivedBytes`. Immutable once started. |
| `RangeDownload` | `false` | Activates `RangeLow` / `RangeHigh` byte bounds. |
| `RangeLow` / `RangeHigh` | `0` | Inclusive offsets when `RangeDownload` is enabled. |

### `RequestConfiguration`

| Field | Notes |
|-|-|
| `Accept` | Request `Accept` header. |
| `Headers` | List of `"Name: value"` strings. Default: `["Accept-Encoding: identity"]`. If you request compression here, also set `AutomaticDecompression` or decompressed bytes will not match the wire payload you saved. |
| `CookieContainer` | Persisted cookies. |
| `KeepAlive` | Default `true`. |
| `ProtocolVersion` | Default `HttpVersion.Version11`. |
| `UserAgent` | Default `null`. |
| `Proxy` | `null` uses the system proxy; `new WebProxy()` with no address disables proxying. |
| `Authorization` | `AuthenticationHeaderValue` for bearer or basic schemes. |
| `AutomaticDecompression` | `DecompressionMethods` mirror for `Accept-Encoding`. |

## `RemoteFileResolver`

```csharp
var info = await RemoteFileResolver.ResolveAsync("https://host/path/file.bin");
// info.FileName, info.TotalBytes, info.AcceptsRanges
```

Performs a `HEAD` (falling back to ranged `GET`) to surface size and range support without downloading bytes.

## `DownloadPackage`

| Member | Type | Purpose |
|-|-|-|
| `Url` | `string` | Source URL. |
| `FileName` | `string` | Resolved target name. |
| `TotalFileSize` | `long` | Total bytes expected. |
| `ReceivedBytesSize` | `long` | Bytes persisted so far. |
| `Chunks` | `IReadOnlyList<DownloadChunk>` | Per-chunk state and offsets. |
| `Status` | `DownloadStatus` | Lifecycle state. |
| `Save()` / `Load()` | — | Optional manual serialization for portable resumption. |

Files produced by a completed run are byte-identical to the server payload. The temporary file is renamed atomically on success; on failure it remains at `DownloadFileExtension` for manual resumption or inspection.

## Examples

### Basic download

```csharp
using Downloader;

var downloader = new DownloadService();

downloader.DownloadFileCompleted += (_, e) =>
{
if (e.Error is not null)
Console.WriteLine($"Failed: {e.Error.Message}");
else if (e.Cancelled)
Console.WriteLine("Stopped by caller.");
else
Console.WriteLine("Completed.");
};

await downloader.DownloadFileTaskAsync(
"https://host.com/test-file.zip",
@"C:\temp\test-file.zip");
```

### Multipart download with progress reporting

```csharp
var configuration = new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true,
ParallelCount = 4,
MaxTryAgainOnFailure = 5,
MaximumMemoryBufferBytes = 50 * 1024 * 1024
};

var downloader = new DownloadService(configuration);

downloader.DownloadProgressChanged += (_, e) =>
Console.WriteLine($"{e.ProgressPercentage:F1}% | {e.BytesPerSecondSpeed:F0} B/s | {e.ReceivedBytesSize}/{e.TotalBytesToReceive}");

await downloader.DownloadFileTaskAsync(
"https://host.com/large-archive.bin",
@"C:\temp\large-archive.bin");
```

### Fluent builder

```csharp
using Downloader;

await DownloadBuilder
.New()
.WithUrl("https://host.com/test-file.zip")
.WithDirectory(@"C:\temp")
.WithConfiguration(new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true
})
.Build()
.StartAsync();
```

### Download into a MemoryStream

```csharp
var downloader = new DownloadService();

Stream destination = await downloader.DownloadFileTaskAsync(
"https://host.com/test-file.zip");

// Serialize or process the bytes directly:
if (destination is MemoryStream buffer)
{
buffer.Position = 0;
var bytes = buffer.ToArray();
}
```

### Pause and resume

```csharp
var downloader = new DownloadService(new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true
});

var downloadTask = downloader.DownloadFileTaskAsync(
"https://host.com/large-file.iso",
@"C:\temp\large-file.iso");

// Halt without discarding state.
await downloader.PauseAsync();
Console.WriteLine($"Status after pause: {downloader.Package.Status}");

// Continue from the exact byte offsets already persisted.
await downloader.ResumeAsync();
await downloadTask;
```

### Automatic resume across process restarts

```csharp
var configuration = new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true,
EnableAutoResumeDownload = true,
DownloadFileExtension = ".download"
};

string url = "https://host.com/large-file.iso";
string path = @"C:\temp\large-file.iso";

var downloader = new DownloadService(configuration);
await downloader.DownloadFileTaskAsync(url, path);

// If the process terminates mid-transfer, a subsequent run with the same
// URL, path, and EnableAutoResumeDownload enabled detects the package
// metadata embedded in the.download file and resumes from the last
// persisted chunk offsets. No manual serialization is required.
```

### Manual serialization of the download package

```csharp
using Downloader;

var downloader = new DownloadService(new DownloadConfiguration
{
ChunkCount = 8,
ParallelDownload = true
});

// Persist package state at any point during the transfer.
byte[] state = downloader.Package.ToBytes();
File.WriteAllBytes(@"C:\temp\package.state", state);

// Later, restore and hand it back to a fresh service instance.
byte[] restored = File.ReadAllBytes(@"C:\temp\package.state");
var package = DownloadPackage.FromBytes(restored);

var resumeService = new DownloadService(new DownloadConfiguration
{
ChunkCount = package.ChunkCount,
ParallelDownload = true
});

await resumeService.DownloadFileTaskAsync(package, package.Path);
```

### Resolve file metadata without downloading

```csharp
using Downloader;

var resolver = new RemoteFileResolver();
var remote = await resolver.GetFileInfoAsync(
"https://host.com/large-file.iso",
new DownloadConfiguration());

Console.WriteLine($"FileName: {remote.FileName}");
Console.WriteLine($"Length: {remote.Length}");
Console.WriteLine($"AcceptRanges: {remote.AcceptRanges}");
```

### Byte-range download

```csharp
var downloader = new DownloadService(new DownloadConfiguration
{
RangeDownload = true,
RangeLow = 0,
RangeHigh = 1024 * 1024, // first 1 MiB
ChunkCount = 1
});

await downloader.DownloadFileTaskAsync(
"https://host.com/large-file.iso",
@"C:\temp\large-file-head.bin");
```

### Custom speed limit

```csharp
var configuration = new DownloadConfiguration
{
ChunkCount = 4,
ParallelDownload = true,
MaximumBytesPerSecond = 2 * 1024 * 1024 // 2 MiB/s
};

var downloader = new DownloadService(configuration);

// Adjust while a transfer is in flight.
downloader.DownloadProgressChanged += (_, _) =>
{
if (downloader.Package.Status == DownloadStatus.Running)
downloader.MaximumBytesPerSecond = 4 * 1024 * 1024;
};

await downloader.DownloadFileTaskAsync(
"https://host.com/large-file.iso",
@"C:\temp\large-file.iso");
```

### Live streaming with ordered byte delivery

```csharp
var downloader = new DownloadService(new DownloadConfiguration
{
EnableLiveStreaming = true,
MaximumMemoryBufferBytes = 20 * 1024 * 1024
});

downloader.DownloadProgressChanged += (_, e) =>
{
// ReceivedBytes arrive in file order; each block reaches this handler.
if (e.ReceivedBytes is { Length: > 0 } block)
{
// Push block to a decoder, socket, or buffer.
}
};

await downloader.DownloadFileTaskAsync(
"https://host.com/audio.mp3",
@"C:\temp\audio.mp3");
```

### Custom HttpClient with IHttpClientFactory

```csharp
using System.Net.Http;
using Downloader;

var handler = new SocketsHttpHandler
{
AutomaticDecompression = System.Net.DecompressionMethods.None,
PooledConnectionLifetime = TimeSpan.FromMinutes(5)
};

using var httpClient = new HttpClient(handler);

var downloader = new DownloadService(
new DownloadConfiguration(),
httpClient);

await downloader.DownloadFileTaskAsync(
"https://host.com/protected-asset.zip",
@"C:\temp\protected-asset.zip");
```

### Error handling contract

```csharp
var downloader = new DownloadService(configuration);

TaskCompletionSource<Exception?> completion = new();

downloader.DownloadFileCompleted += (_, e) =>
completion.TrySetResult(e.Error);

await downloader.DownloadFileTaskAsync(url, path);

// DownloadFileTaskAsync itself never throws on transfer failure.
Exception? failure = await completion.Task;
if (failure is IncompleteDownloadException incomplete)
Console.WriteLine($"Server ended stream early: {incomplete.Message}");
else if (failure is not null)
Console.WriteLine($"Transfer failed: {failure.Message}");

// The terminal outcome is also readable from the package.
DownloadStatus status = downloader.Package.Status; // Completed | Stopped | Failed
```

## License

Downloader is distributed under the MIT License. The full license text ships with the source tree in a `LICENSE` file, and the same terms apply to every package published from this repository.

In practice, that means:

- **Use** — you may use Downloader in personal, internal, and commercial applications without restriction.
- **Modify** — you may change the source to fit your needs, including for private forks.
- **Distribute** — you may redistribute original or modified copies, including as part of a larger work, provided the copyright notice and permission notice are included.
- **Sublicense** — you may grant the same rights to downstream recipients of your derivative work.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

When redistributing, keep the `LICENSE` file intact alongside any compiled or source artifacts you ship. If you publish a fork or a derivative package, retain the original copyright attribution and note your changes.

For the authoritative terms, read the `LICENSE` file at the root of the repository — that document governs, and this summary is provided only as a convenience.