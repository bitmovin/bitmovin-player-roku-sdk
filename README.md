# Bitmovin Player Roku SDK

Release packages of the Bitmovin Player Roku SDK. Each [release](https://github.com/bitmovin/bitmovin-player-roku-sdk/releases)
contains `bitmovinplayer.zip` and its SHA-256 checksum. Release notes: https://developer.bitmovin.com/playback/docs/release-notes-roku

## Recommended: bundle the SDK in your channel

Download the version you want and add the SDK to your channel's `components`
folder, so your app does not depend on any Bitmovin host at runtime. Pin a
version and update it as part of your normal release process.

## Do not load the ZIP from GitHub at runtime

These release URLs are a download source, not a CDN. Do not point
`ComponentLibrary.uri` at them from production channels. If you need to load
the SDK remotely, host the exact ZIP on infrastructure you control.

## cdn.bitmovin.com

Public delivery of SDK files from cdn.bitmovin.com ends on 1 June 2027. If your
channel loads `https://cdn.bitmovin.com/player/roku/1/bitmovinplayer.zip` (or a pinned
version), switch to one of the options above before 1 April 2027.

## Verify a download

```sh
sha256sum -c bitmovinplayer.zip.sha256   # or: shasum -a 256 -c
```

Use of the SDK is subject to your Bitmovin license agreement.
