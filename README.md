# russian-videos-c1

Russian C1 course media: 30 days of `dayNN/1080.mp4`, `dayNN/720.mp4`, `dayNN/480.mp4`, `dayNN/ar.vtt` and `dayNN/lines/dayNN-lineNNN.mp3`.

## Two renditions are derived, not producer output

The producer's day30 masters exceed GitHub's 100 MB file limit, so they were re-encoded on the publishing side:

| file | producer bytes / sha256 | here bytes / sha256 |
| --- | --- | --- |
| day30/1080.mp4 | 176,071,017 / bfd6477eeac03b84b06241c933aae17095c1476744834e04767519dcc7e94253 | 92,284,989 / 5fdd33993e1b2c47a8d09d5fd60779ecdff6e5dac4a5295970e9c10cda3311f4 |
| day30/720.mp4 | 120,060,864 / 01914755ad6c6181d448180b29381903c238ef5da5e04a19fb6436f2451d5f25 | 90,817,740 / 1f1b0994956451fedeae5b79e1a8b90b4c2f883001e639858b8ceefe74aab6f2 |

Method: libx264, preset veryfast, 1080 at CRF 26 capped 330k, 720 at CRF 24 capped 360k, resolution and 30 fps unchanged, audio stream copied bit-for-bit. Checked against the originals: duration 1555.133 s (1080) and 1555.156 s (720) unchanged, 46,654 frames both, audio stream md5 identical (2e53718f0ff2d874e01a85afcfbf5504 and 0d82666a00ee7bd97244be9f3d31427a), sampled frames visually identical with the on-screen text sharp.

Every other file is the producer's, byte for byte, and was verified against the per-day manifest and SHA256SUMS.txt before upload.
