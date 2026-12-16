# Khan-light-engines

Optional playback engines for the OskolKhan light installer: release `core-N` (mpv), `rife-N` (RIFE engine and
networks), `manifest` (manifest.txt, the list the installer reads). Files are split into 10 MB parts; the installer
checks every pack against the SHA-256 in the manifest, whose own hash is pinned by
`links.txt` in batistawwf64/Khan-light-links.
