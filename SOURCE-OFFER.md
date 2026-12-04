# Source offer for the FFmpeg tools inside Scaen

Scaen contains two command-line programs, `ffmpeg` and `ffprobe`, that run as separate processes. They are **free software under the GNU General Public License, version 3**. Scaen itself is
not covered by the GPL (see the Terms of Use). This page is the written offer required by GPLv3 section 6.

## The exact build

```
ffmpeg version 8.1.2-https://www.martin-riedl.de
configuration: --prefix=/Volumes/ffmpeg_arm64/out --pkg-config-flags=--static --extra-version='https://www.martin-riedl.de' --enable-gray --enable-libxml2 --enable-version3 --enable-gpl
  --enable-openssl --enable-libfreetype --enable-fontconfig --enable-libharfbuzz --enable-libsnappy --enable-libsrt --enable-libvmaf --enable-libass --enable-libklvanc --enable-libzimg
  --enable-libzvbi --enable-libaom --enable-libdav1d --enable-libopenh264 --enable-libopenjpeg --enable-librav1e --enable-libsvtav1 --enable-libvpx --enable-libvvenc --enable-libwebp
  --enable-libx264 --enable-libx265 --enable-libmp3lame --enable-libopus --enable-libvorbis --enable-libtheora
binary origin: https://ffmpeg.martin-riedl.de/download/macos/arm64/1783011502_8.1.2/ffmpeg.zip
```

It was not built with `--enable-nonfree`.

## Where the source is

- **FFmpeg 8.1.2 source code**, exactly as released: https://github.com/Adityasamant011/scaen/releases/tag/ffmpeg-8.1.2-source (file `ffmpeg-8.1.2.tar.xz`, with its SHA-256).
- **The libraries compiled into the build** (x264, x265, libvvenc, libaom, SVT-AV1, rav1e, libopenh264, libass, zimg and the others listed above),
  at the versions the builder lists for this build, and the **builder's build scripts**: the same release,
  file `ffmpeg-8.1.2-library-sources.tar` (with a SHA-256 for each archive inside it). For x264, which has no numbered releases, it holds the
  project's stable branch of the same core version (165). The builder's own pages are at https://ffmpeg.martin-riedl.de/.
- **Anything else:** if you cannot get the complete corresponding source from those places, open an issue at https://github.com/Adityasamant011/scaen/issues and the source will be provided. This offer is valid for at least
  three years from the date you received Scaen, for as long as Scaen with these programs is distributed, and for anyone who has a copy.

## The FFmpeg libraries (LGPL)

Scaen also loads FFmpeg's libraries (`libavcodec`, `libavformat`, `libavutil` and the others) to decode video. They are built without any GPL
or non-free part and are licensed under the **GNU Lesser General Public License, version 2.1 or later**. On the Mac they are built from the
unmodified `ffmpeg-8.1.4.tar.xz`, published with its SHA-256 on the same
[source release page](https://github.com/Adityasamant011/scaen/releases/tag/ffmpeg-8.1.2-source). The build settings are in the app at
`Resources/native-decode/manifest.json`. They are separate files, and you may replace them with your own compatible build.

The GPL licence text ships inside the app at `Resources/ffmpeg/LICENSE.txt`.
