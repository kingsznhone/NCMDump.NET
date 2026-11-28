# NCMDump.NET

[![GitHub Stars](https://img.shields.io/github/stars/kingsznhone/NCMDump.NET?style=flat-square)](https://github.com/kingsznhone/NCMDump.NET/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/kingsznhone/NCMDump.NET?style=flat-square)](https://github.com/kingsznhone/NCMDump.NET/network/members)
[![GitHub Issues](https://img.shields.io/github/issues/kingsznhone/NCMDump.NET?style=flat-square)](https://github.com/kingsznhone/NCMDump.NET/issues)
[![GitHub License](https://img.shields.io/github/license/kingsznhone/NCMDump.NET?style=flat-square)](https://github.com/kingsznhone/NCMDump.NET/blob/master/LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/kingsznhone/NCMDump.NET?style=flat-square)](https://github.com/kingsznhone/NCMDump.NET/releases/latest)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)

Decipher .ncm file to mp3 || flac

<img src="./README/Demo2.3.png" alt="demo" width="400">
## Feature

Highly Optimized Corelib.

Keep ID3 tags and cover image.

<img src="./README/Result.png"/>

### [Change Log](./ChangeLog.md)

## System Requirement

```Windows 11 10.0.22000.0``` & ```.NET 10 Desktop Runtime``` (Minimum)

Linux with .NET 10 runtime

## Usage

### CLI

```bash
ncmdump <file_or_directory> [file_or_directory]... [-o <output_dir>] [-d <depth>]
```

Drag .ncm file or directory on exe

### GUI

Don't ask, Just use.

## API

### ConvertAsync

```csharp
Task<bool> ConvertAsync(string path, string? outputDir = null, CancellationToken cancellationToken = default)
```

Convert NCM file into MP3/FLAC format asynchronously.

#### Parameters

- `path` - File path to a .ncm file.
- `outputDir` - Optional output directory. When null, output is placed next to the source file. (since v2.7.0)
- `cancellationToken` - Cancellation token.

#### Return

`true` if conversion succeeded.

## Benchmarks

A BenchmarkDotNet project that reports decrypt-stream throughput for .NET 10 and .NET 11 lives in `src/NCMDump.Benchmarks`. It is not part of `dotnet test`.

```bash
dotnet run -c Release --project src/NCMDump.Benchmarks -f net10.0 -p:Platform=x64
```

Each run produces separate `.NET 10.0` and `.NET 11.0` jobs. Reports are written to `BenchmarkDotNet.Artifacts/`.

## Reference
<https://github.com/mono/taglib-sharp>

<https://github.com/lepoco/wpfui>

<https://github.com/anonymous5l/ncmdump>

## Stargazers over time

## Star History

<a href="https://www.star-history.com/?repos=kingsznhone%2Fncmdump.net&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=kingsznhone/ncmdump.net&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=kingsznhone/ncmdump.net&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=kingsznhone/ncmdump.net&type=date&legend=top-left" />
 </picture>
</a>
