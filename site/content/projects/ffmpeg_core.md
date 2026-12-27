---
title: 'ffmpeg_core'
description: 'Probe, transcode and transform media from Ruby without assembling FFmpeg commands by hand.'
github: 'https://github.com/alec-c4/ffmpeg_core'
tags: ['Ruby', 'FFmpeg', 'Media Processing']
types: ['open-source']
order: 9
---

FFmpeg is a terrific media tool. Building and debugging its command lines inside a Ruby application can be less terrific.

FFmpegCore provides a Ruby interface to FFmpeg and FFprobe, with media metadata, progress callbacks and errors that include execution context. It has no runtime gem dependencies; you still need FFmpeg installed on the machine.

## What you get

- Video and audio transcoding, quality presets, metadata and filters.
- Trimming, audio extraction, screenshots and multi-input composition.
- Hardware encoder selection with software fallback where supported.
- Detailed errors and progress reporting for background media processing.

## Try it

```ruby
require "ffmpeg_core"

movie = FFmpegCore::Movie.new("input.webm")
movie.transcode("output.mp4", video_codec: "libx264",
                audio_codec: "aac", resolution: "1280x720") do |progress|
  puts "#{(progress * 100).round}%"
end
```

Requires Ruby 3.3+ and FFmpeg. Advanced encoder and metadata features may require particular FFmpeg versions or hardware. Check the [README](https://github.com/alec-c4/ffmpeg_core) before choosing an encoder.
