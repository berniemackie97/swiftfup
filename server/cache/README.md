# SwiftFUP Cache Directory

This directory should contain OSRS cache files for the SwiftFUP server to serve.

## Where to Get Cache Files

### Option 1: From RuneLite Client
```bash
# Linux/macOS
cp -r ~/.runelite/cache/* ./

# Windows
xcopy "%USERPROFILE%\.runelite\cache\*" . /E /I
```

### Option 2: From Tarnish Project
```bash
# Copy from Tarnish game-server cache
cp -r ../../tarnish/game-server/data/cache/* ./
```

### Option 3: Download Cache
Download the latest OSRS cache from a trusted source and extract here.

## Required Files

The cache directory should contain:
- `main_file_cache.dat2`
- `main_file_cache.idx0` through `main_file_cache.idx255`

## Note

Cache files are ignored by Git (added to `.gitignore`) because they are:
- Very large (100+ MB)
- Binary files that change frequently
- Available from multiple sources

## Verification

After placing cache files, you can verify the server loads them correctly:

```bash
./gradlew run
```

Expected output:
```
Loading cache from: cache
Loaded 256 indices with XXXXX files
Generated checksum manifest: X.X MB (compressed: X.X MB)
Server bound to ports: [43595]
```
