# spfk-jxl

[![Version](https://img.shields.io/github/v/tag/ryanfrancesconi/spfk-jxl)](https://github.com/ryanfrancesconi/spfk-jxl/tags)
[![Swift](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-jxl%2Fbadge%3Ftype%3Dswift-versions)](https://swiftpackageindex.com/ryanfrancesconi/spfk-jxl)
[![Platforms](https://img.shields.io/endpoint?url=https%3A%2F%2Fswiftpackageindex.com%2Fapi%2Fpackages%2Fryanfrancesconi%2Fspfk-jxl%2Fbadge%3Ftype%3Dplatforms)](https://swiftpackageindex.com/ryanfrancesconi/spfk-jxl)

JPEG XL encoding for [spfk-image](https://github.com/ryanfrancesconi/spfk-image)'s image converter.
ImageIO reads JPEG XL but cannot write it. This package vendors
[libjxl](https://github.com/libjxl/libjxl) and its dependencies (Highway, skcms, Brotli) as source
and provides `JXLImageEncoder`. The libjxl C API is also available as its own library product.

## Features

- `JXLImageEncoder`, an `ImageFileEncoder` for `public.jpeg-xl`. Its initializer returns `nil` on a
  system that does not declare that type.

## Concurrency

Swift 6 language mode with strict concurrency checking. An encode is synchronous and owns its own
libjxl encoder and worker-thread runner. Once the calling task is cancelled the runner refuses
libjxl's next stage, and the encode throws `CancellationError`.

## License

The root `LICENSE` (MIT) covers this packaging only. libjxl, Highway, skcms and Brotli are under
their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## About

[Spongefork](https://spongefork.com) is a small software studio in Portland, Oregon. Founded in [1999](https://spongefork.com/history/) by musician and developer [Ryan Francesconi](https://ryanfrancesconi.com/), Spongefork began as a live audio improvisation instrument of the same name. From 2026, it returns as a home for media tools and experiments for anyone curating collections of sound, photos or video. Alongside the apps, Spongefork shares open source components on [GitHub](https://github.com/ryanfrancesconi).
