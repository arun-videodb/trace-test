# trace-test

Smoke-test repository for the `trace` CLI end-to-end pipeline.

This README exists to give the trace recorder something to capture:
file save events, a non-empty diff, and progress moments the clip
selector can rank.

## What the recording covers

A short session editing this README, with three saves spaced a few
seconds apart, and brief narration explaining the test setup.

## Verification

After `trace generate`, this PR should receive a comment containing an
HLS `.m3u8` URL produced by `Timeline.generate_stream()`.
