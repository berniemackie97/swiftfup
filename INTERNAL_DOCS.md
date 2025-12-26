# SwiftFUP - Internal Documentation

> **Comprehensive onboarding guide for understanding the SwiftFUP (Swift File Update Protocol) cache file server architecture and implementation.**

---

## Table of Contents

1. [What is SwiftFUP?](#what-is-swiftfup)
2. [Getting Started](#getting-started)
3. [Architecture](#architecture)
4. [How It Works](#how-it-works)
5. [Network Protocol](#network-protocol)
6. [Integration with Tarnish](#integration-with-tarnish)
7. [Development Guide](#development-guide)
8. [Configuration](#configuration)
9. [Performance Optimization](#performance-optimization)
10. [Deployment](#deployment)

---

## What is SwiftFUP?

### Overview

**SwiftFUP (Swift File Update Protocol)** is a high-performance, production-ready file server designed specifically for serving RuneScape/OSRS cache files to game clients.

**Version:** 3.7.1

**Key Features:**
- **Blazing Fast:** Pre-encoded responses with zero-copy transfer
- **Integrity Validation:** CRC32 checksums for all files
- **Smart Caching:** Client-side disk cache with checksum validation
- **Auto-Reconnection:** Exponential backoff with failover support
- **Lock-Free:** MPSC queues for concurrent request handling
- **Platform Optimized:** Uses io_uring (Linux), epoll, kqueue, or NIO

### Use Cases

1. **OSRS Private Servers** - Serve cache files to custom clients
2. **Cache Updates** - Efficient distribution of cache updates
3. **Development** - Local cache server for testing
4. **Production** - High-availability file serving with failover

### Why SwiftFUP?

**Traditional HTTP/FTP Issues:**
- High overhead per request
- TCP connection establishment cost
- HTTP header parsing
- No built-in integrity validation
- Poor performance for many small files

**SwiftFUP Solutions:**
- Minimal protocol overhead (7 bytes per response)
- Persistent TCP connection
- Binary protocol (no parsing)
- Built-in CRC32 validation
- Pre-encoded responses in memory

**Performance Comparison:**
- HTTP: ~5-10ms per small file
- SwiftFUP: ~0.1-0.5ms per small file (10-100x faster)

---

## Getting Started

### Prerequisites

- **JDK 21** - Required for server
- **Gradle** - Build system (wrapper included)
- **OSRS Cache** - Cache files to serve

### Directory Structure

```
swiftfup/
├── common/                   # Shared utilities (Kotlin)
│   └── src/main/kotlin/
│       └── org/jire/swiftfup/common/
│           └── GzipCompression.kt
│
├── server/                   # File server (Kotlin)
│   ├── src/main/kotlin/
│   │   └── org/jire/swiftfup/server/
│   │       ├── Main.kt
│   │       ├── FileServer.kt
│   │       ├── FileResponses.kt
│   │       ├── FilePair.kt
│   │       └── net/
│   ├── cache/                # Place cache files here
│   └── build.gradle.kts
│
├── client/                   # Client library (Java 11)
│   ├── src/main/java/
│   │   └── org/jire/swiftfup/client/
│   │       ├── SwiftFUP.java
│   │       ├── FileClient.java
│   │       ├── FileRequests.java
│   │       └── (other client files)
│   └── build.gradle.kts
│
├── packing/                  # Cache packing utilities
├── build.gradle.kts          # Root build configuration
└── settings.gradle.kts       # Multi-module setup
```

### Building

```bash
# Build all modules
./gradlew build

# Build only server
./gradlew :server:build

# Build only client
./gradlew :client:build
```

### Running the Server

**Via Gradle (Development):**
```bash
./gradlew :server:run
```

**Via JAR (Production):**
```bash
java -jar server/build/libs/SwiftFUP-server-3.7.1.jar [cache_path] [port1] [port2] ...
```

**Arguments:**
- `cache_path` - Path to cache directory (default: "cache")
- `port1, port2, ...` - Ports to bind (default: 43595)

**Examples:**
```bash
# Use default cache path and port
java -jar SwiftFUP-server-3.7.1.jar

# Custom cache path
java -jar SwiftFUP-server-3.7.1.jar /path/to/cache

# Custom cache path and multiple ports
java -jar SwiftFUP-server-3.7.1.jar /path/to/cache 43595 43596
```

**Startup Output:**
```
Loading cache from: cache
Loaded 256 indices with 524,288 files
Generated checksum manifest: 4.2 MB (compressed: 1.1 MB)
Server bound to ports: [43595]
SwiftFUP server started (version 3)
```

### Using the Client

**Java Example:**

```java
import org.jire.swiftfup.client.*;

// Create SwiftFUP instance
SwiftFUP swiftFUP = SwiftFUP.create(fileStore, decompressedListener);

// Initialize request handler
swiftFUP.initializeFileRequests();

// Connect to server
swiftFUP.initializeFileClient(
    FileClientGroups.ONE_THREAD,
    () -> System.out.println("Connecting..."),
    () -> System.out.println("Connected!"),
    new InetSocketAddress("localhost", 43595)
);

// Start background processor
swiftFUP.startAutoProcessor();

// Wait for checksums
swiftFUP.getFileRequests().checksums().join();

// Request a file
FileResponse response = swiftFUP.getFileRequests()
    .filePair(0, 100)  // Index 0, file 100
    .join();

byte[] data = response.getData();
```

---

## Architecture

### Module Overview

```
┌──────────────────────────────────────────────────────────┐
│                      SwiftFUP                            │
├──────────────────────────────────────────────────────────┤
│  Common Module                                           │
│  - GZIP compression utilities                            │
│  - Shared between server and client                      │
└──────────────────────────────────────────────────────────┘
        ▲                           ▲
        │                           │
┌───────┴─────────┐         ┌──────┴────────┐
│  Server Module  │         │ Client Module │
│  (Kotlin)       │         │ (Java 11)     │
├─────────────────┤         ├───────────────┤
│ - FileServer    │         │ - SwiftFUP    │
│ - FileResponses │         │ - FileClient  │
│ - FilePair      │         │ - FileRequests│
│ - Netty Server  │         │ - AutoProcess │
└─────────────────┘         └───────────────┘
```

### Server Architecture

```
                    ┌─────────────────────────────┐
                    │       Main.kt               │
                    │  - Entry point              │
                    │  - Parse arguments          │
                    │  - Start FileServer         │
                    └──────────┬──────────────────┘
                               │
                    ┌──────────▼──────────────────┐
                    │    FileServer.kt            │
                    │  - Netty bootstrap          │
                    │  - Port binding             │
                    │  - Channel initialization   │
                    └──────────┬──────────────────┘
                               │
                    ┌──────────▼──────────────────┐
                    │   FileResponses.kt          │
                    │  - Load cache files         │
                    │  - Generate checksums       │
                    │  - Pre-encode responses     │
                    │  - Store in memory          │
                    └──────────┬──────────────────┘
                               │
        ┌──────────────────────┴──────────────────────┐
        │              Netty Pipeline                  │
        ├──────────────────────────────────────────────┤
        │  1. IdleStateHandler (120s timeout)          │
        │  2. HandshakeRequestDecoder                  │
        │  3. HandshakeRequestHandler                  │
        │      └─> Replace with FileRequest*           │
        │  4. FileRequestDecoder                       │
        │  5. FileRequestHandler                       │
        └──────────────────────────────────────────────┘
```

### Client Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Game Client                           │
│  (Implements FileStore + FileDecompressedListener)      │
└───────────────────────┬─────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────┐
│                  SwiftFUP.java                          │
│  - Facade coordinating all components                   │
│  - Manages lifecycle (init, start, stop)                │
└───────┬─────────────────────────────┬───────────────────┘
        │                             │
┌───────▼──────────┐         ┌────────▼──────────┐
│  FileClient.java │         │ FileRequests.java │
│  - Netty client  │         │ - Request queue   │
│  - Connection    │         │ - Checksum cache  │
│  - Reconnection  │         │ - Disk cache      │
│  - Failover      │         │ - CRC validation  │
└──────────────────┘         └───────────────────┘
        │                             │
        │                    ┌────────▼────────────┐
        │                    │ AutoProcessor.java  │
        │                    │ - Background thread │
        │                    │ - Process requests  │
        │                    │ - FAST or SLOW mode │
        └────────────────────┴─────────────────────┘
```

---

## How It Works

### Server Startup Sequence

#### 1. Load Cache Files

```kotlin
// FileResponses.kt
fun load(cachePath: String) {
    // Open cache with Displee's rs-cache-library
    val cache = Cache.load(cachePath)

    // Iterate all indices (0-255)
    for (index in 0..255) {
        val storage = cache.getStorage(index) ?: continue

        // Iterate all archives in index
        for (archive in 0 until storage.archiveCount) {
            val data = storage.read(archive) ?: continue

            // Calculate CRC32 checksum
            val crc32 = CRC32.hashBytes(data)

            // Create FilePair identifier
            val filePair = FilePair.bitpack(index, archive)

            // Pre-encode response as ByteBuf
            val response = createResponse(filePair, data)

            // Store in map
            responses[filePair] = response
        }
    }

    log("Loaded ${responses.size} files")
}
```

#### 2. Generate Checksum Manifest

```kotlin
// Build manifest structure
val manifest = ByteBuffer.allocate(manifestSize)

// Write index count
manifest.put(indexCount.toByte())

// For each index
for (index in 0..255) {
    val archives = getArchiveCount(index)

    // Write archive count (3 bytes)
    manifest.putMedium(archives)

    // Write CRC32s for each archive (4 bytes each)
    for (archive in 0 until archives) {
        val crc32 = getCRC32(index, archive)
        manifest.putInt(crc32)
    }
}

// GZIP compress
val compressed = GzipCompression.compress(manifest.array())

// Store as special FilePair (31, 524287)
val checksumFilePair = FilePair.bitpack(31, 524287)
responses[checksumFilePair] = createResponse(checksumFilePair, compressed)
```

#### 3. Start Network Server

```kotlin
// FileServer.kt
fun start(cachePath: String, vararg ports: Int) {
    // Load responses into memory
    FileResponses.load(cachePath)

    // Create Netty bootstrap
    val bootstrap = BootstrapFactory.createServer { channel ->
        channel.pipeline().addLast(
            IdleStateHandler(120, 0, 0),
            FileServerChannelInitializer()
        )
    }

    // Bind to ports
    for (port in ports) {
        bootstrap.bind(port).sync()
    }

    log("Server started on ports: ${ports.toList()}")
}
```

### Client Connection Flow

#### Phase 1: Handshake

```
┌────────┐                           ┌────────┐
│ Client │                           │ Server │
└───┬────┘                           └───┬────┘
    │                                    │
    ├───── Handshake Request ───────────>│
    │      [3 bytes: version=3]          │
    │                                    │
    │                        ┌───────────▼────────┐
    │                        │ Validate version   │
    │                        │ version == 3?      │
    │                        └───────────┬────────┘
    │                                    │
    │<──── Handshake Response ───────────┤
    │      [1 byte: status]              │
    │      [3 bytes: server version]     │
    │                                    │
    ▼                                    ▼
```

**Success (status = 0):**
- Client switches pipeline to file request mode
- Server switches pipeline to file request mode
- Connection ready for file requests

**Version Mismatch (status = 1):**
- Connection closed
- Client may retry with different version (not implemented)

#### Phase 2: File Requests

```
┌────────┐                           ┌────────┐
│ Client │                           │ Server │
└───┬────┘                           └───┬────┘
    │                                    │
    ├───── File Request ────────────────>│
    │      [3 bytes: FilePair]           │
    │                                    │
    │                        ┌───────────▼────────┐
    │                        │ Lookup in memory   │
    │                        │ responses[FilePair]│
    │                        └───────────┬────────┘
    │                                    │
    │<──── File Response ────────────────┤
    │      [3 bytes: FilePair echo]      │
    │      [4 bytes: size]               │
    │      [N bytes: data]               │
    │                                    │
    ▼                                    ▼
```

**File Found:**
- Server sends FilePair + size + data
- Client validates CRC32
- Client writes to disk cache
- Client completes CompletableFuture

**File Not Found:**
- Server sends FilePair + size=0
- Client completes future with empty response

### FilePair Encoding

**Purpose:** Pack index (5 bits) and archive (19 bits) into 24 bits (3 bytes)

**Format:**
```
┌─────────────┬────────────────────────────────────┐
│ Bits 0-4    │ Bits 5-23                          │
│ Index       │ Archive/File                       │
│ (0-31)      │ (0-524,287)                        │
└─────────────┴────────────────────────────────────┘
```

**Encoding:**
```kotlin
fun bitpack(index: Int, file: Int): Int {
    return (index and 0x1F) or ((file and 0x7FFFF) shl 5)
}
```

**Decoding:**
```kotlin
fun index(bitpacked: Int): Int {
    return bitpacked and 0x1F
}

fun file(bitpacked: Int): Int {
    return (bitpacked ushr 5) and 0x7FFFF
}
```

**Special FilePair - Checksums:**
```kotlin
val CHECKSUMS = bitpack(31, 524287)  // 0x7FFFFF
```

### Request Processing (Client)

#### 1. Initialize Requests

```java
// SwiftFUP.java
swiftFUP.initializeFileRequests(
    expectedRequests,  // Capacity (default: 524,288)
    ignoreChecksums,   // Skip CRC validation (default: false)
    fileStore,         // Disk cache implementation
    listener           // Decompression callback
);
```

#### 2. Request Checksums

```java
// First request after connection
FileResponse checksums = fileRequests.checksums().join();

// Decompress GZIP
byte[] manifest = GZIPDecompressor.decompress(checksums.getData());

// Parse CRC32s
ByteBuffer buffer = ByteBuffer.wrap(manifest);
int indexCount = buffer.get() & 0xFF;

for (int index = 0; index < indexCount; index++) {
    int archiveCount = buffer.getMedium();

    for (int archive = 0; archive < archiveCount; archive++) {
        int crc32 = buffer.getInt();

        // Store for validation
        int filePair = FilePair.bitpack(index, archive);
        crc32Map.put(filePair, crc32);
    }
}
```

#### 3. Request File

```java
// Game thread requests a file
CompletableFuture<FileResponse> future =
    fileRequests.filePair(index, archive);

// AutoProcessor thread processes
while (autoProcessor.running) {
    fileRequests.processPendingRequests();
    Thread.sleep(autoProcessor.getSleepDuration());
}
```

#### 4. Process Pending Request

```java
// FileRequests.java
void processPendingRequests() {
    // Poll from pending queue
    int filePair = pendingRequests.poll();
    if (filePair == -1) return;

    // Check disk cache
    FileIndex index = fileStore.getIndex(FilePair.index(filePair));
    byte[] cached = index.getFile(FilePair.file(filePair));

    if (cached != null) {
        // Validate CRC32
        int actualCRC = CRC32.hashBytes(cached);
        int expectedCRC = crc32Map.get(filePair);

        if (actualCRC == expectedCRC || ignoreChecksums) {
            // Use cached file
            completeRequest(filePair, cached);
            return;
        }
    }

    // Request from server
    fileClient.requestFile(filePair);
}
```

#### 5. Receive Response

```java
// FileResponseHandler.java
void channelRead(ctx, response) {
    int filePair = response.getFilePair();
    byte[] data = response.getData();

    // Validate CRC32
    int actualCRC = CRC32.hashBytes(data);
    int expectedCRC = fileRequests.getCRC32(filePair);

    if (actualCRC != expectedCRC && !ignoreChecksums) {
        log.error("CRC mismatch for {}", filePair);
        return;
    }

    // Write to disk cache
    FileIndex index = fileStore.getIndex(FilePair.index(filePair));
    index.writeFile(FilePair.file(filePair), data);

    // Add to completion queue
    completedResponses.offer(response);
}
```

#### 6. Complete Future

```java
// FileRequests.java
void processCompletedResponses() {
    FileResponse response;
    while ((response = completedResponses.poll()) != null) {
        int filePair = response.getFilePair();

        // Get pending future
        FileRequest request = activeRequests.remove(filePair);
        if (request != null) {
            // Complete CompletableFuture
            request.complete(response);
        }
    }
}
```

---

## Network Protocol

### Protocol Specification

**Version:** 3

**Byte Order:** Big-endian (network byte order)

### Message Types

#### 1. Handshake Request (Client → Server)

```
Offset | Size | Type      | Value      | Description
-------|------|-----------|------------|---------------------------
0      | 3    | UMedium   | 3          | Protocol version
```

**Java Encoding:**
```java
// HandshakeRequestEncoder.java
buffer.writeMedium(SwiftFUP.VERSION);  // 3
```

**Kotlin Decoding:**
```kotlin
// HandshakeRequestDecoder.kt
val version = buffer.readUnsignedMedium()
```

#### 2. Handshake Response (Server → Client)

**Success:**
```
Offset | Size | Type      | Description
-------|------|-----------|---------------------------
0      | 1    | UByte     | Status (0 = success)
1      | 3    | UMedium   | Server version
```

**Version Mismatch:**
```
Offset | Size | Type      | Description
-------|------|-----------|---------------------------
0      | 1    | UByte     | Status (1 = mismatch)
```

**Kotlin Encoding:**
```kotlin
// HandshakeRequestHandler.kt
if (version == VERSION) {
    // Success
    ctx.writeAndFlush(
        Unpooled.buffer(4)
            .writeByte(0)          // Status: success
            .writeMedium(VERSION)  // Server version
    )
} else {
    // Mismatch
    ctx.writeAndFlush(
        Unpooled.buffer(1)
            .writeByte(1)          // Status: mismatch
    )
    ctx.close()
}
```

**Java Decoding:**
```java
// HandshakeResponseDecoder.java
int status = buffer.readUnsignedByte();

if (status == 0) {
    int serverVersion = buffer.readUnsignedMedium();
    // Success
} else {
    // Failure
}
```

#### 3. File Request (Client → Server)

```
Offset | Size | Type      | Description
-------|------|-----------|---------------------------
0      | 3    | UMedium   | FilePair (bitpacked)
```

**Java Encoding:**
```java
// FileRequestEncoder.java
int filePair = FilePair.bitpack(index, archive);
buffer.writeMedium(filePair);
```

#### 4. File Response (Server → Client)

```
Offset | Size | Type      | Description
-------|------|-----------|---------------------------
0      | 3    | UMedium   | FilePair (echo)
3      | 4    | Int       | Data size (bytes)
7      | N    | Bytes     | File data (if size > 0)
```

**Kotlin Encoding:**
```kotlin
// FileResponses.kt
fun createResponse(filePair: Int, data: ByteArray): ByteBuf {
    return Unpooled.buffer(7 + data.size)
        .writeMedium(filePair)
        .writeInt(data.size)
        .writeBytes(data)
}
```

**Java Decoding:**
```java
// FileResponseDecoder.java
int filePair = buffer.readUnsignedMedium();
int size = buffer.readInt();

if (size > 0) {
    byte[] data = new byte[size];
    buffer.readBytes(data);
    // File found
} else {
    // File not found
}
```

### State Machine

**Server Pipeline States:**
```
┌─────────────────┐
│   HANDSHAKE     │ ← Initial state
└────────┬────────┘
         │ (version validated)
         ▼
┌─────────────────┐
│  FILE_REQUEST   │ ← Active state
└─────────────────┘
```

**Client Pipeline States:**
```
┌─────────────────┐
│   HANDSHAKE     │ ← Initial state
└────────┬────────┘
         │ (status = 0)
         ▼
┌─────────────────┐
│  FILE_REQUEST   │ ← Active state
└─────────────────┘
```

---

## Integration with Tarnish

### Configuration

**Tarnish Client Configuration:**

File: `game-client/src/main/java/com/osroyale/Configuration.java`

```java
public class Configuration {
    // SwiftFUP settings
    public static final boolean USE_UPDATE_SERVER = true;
    public static final String DEV_CACHE_ADDRESS = "localhost";
    public static final int DEV_CACHE_PORT = 43595;
    public static final String LIVE_CACHE_ADDRESS = "cache.tarnishps.com";
    public static final int LIVE_CACHE_PORT = 43595;
}
```

### Client Integration

**Step 1: Implement Interfaces**

```java
public class Client extends GameEngine
    implements FileStore, FileDecompressedListener, RSClient {

    // FileStore implementation
    @Override
    public FileIndex getIndex(int index) {
        return rsFileStore.getIndex(index);
    }

    // FileDecompressedListener implementation
    @Override
    public void onFileDecompressed(int index, int file, byte[] data) {
        // Handle decompressed file (e.g., update UI)
    }
}
```

**Step 2: Initialize SwiftFUP**

```java
// Create SwiftFUP instance
swiftFUP = SwiftFUP.create(this, this);

// Initialize file requests
swiftFUP.initializeFileRequests();

// Determine server address
String address = isDevMode ? DEV_CACHE_ADDRESS : LIVE_CACHE_ADDRESS;
int port = isDevMode ? DEV_CACHE_PORT : LIVE_CACHE_PORT;

// Connect to server
swiftFUP.initializeFileClient(
    FileClientGroups.ONE_THREAD,
    () -> drawLoadingText(14, "Connecting to update server..."),
    () -> drawLoadingText(14, "Connected!"),
    new InetSocketAddress(address, port)
);
```

**Step 3: Start Auto Processor**

```java
// Start background request processing
swiftFUP.startAutoProcessor(AutoProcessors.FAST);
```

**Step 4: Request Checksums**

```java
// Wait for checksums before proceeding
FileResponse checksums = swiftFUP.getFileRequests().checksums().join();

// Now safe to request other files
```

**Step 5: Request Game Files**

```java
// Request files as needed
for (int index = 0; index < indexCount; index++) {
    FileIndex fileIndex = fileStore.getIndex(index);
    int archiveCount = fileIndex.getArchiveCount();

    for (int archive = 0; archive < archiveCount; archive++) {
        swiftFUP.getFileRequests()
            .filePair(index, archive)
            .thenAccept(response -> {
                // File loaded
                byte[] data = response.getData();
                // Process data
            });
    }
}
```

### Disk Cache Implementation

**RSFileStore.java** implements `FileIndex`:

```java
public final class RSFileStore implements FileIndex {

    private final RandomAccessFile raf;

    @Override
    public byte[] getFile(int fileID) {
        // Read from RAF using 520-byte sector format
        return readFile(fileID);
    }

    @Override
    public void writeFile(int fileID, byte[] data) {
        // Write to RAF using 520-byte sector format
        writeFile(data.length, data, fileID);
    }
}
```

**Sector Format:**
```
┌──────────────────────────────────────────────┐
│ Header (8 bytes)                             │
│ - File ID (2 bytes)                          │
│ - Current position (2 bytes)                 │
│ - Next sector ID (3 bytes)                   │
│ - Index (1 byte)                             │
├──────────────────────────────────────────────┤
│ Data (512 bytes)                             │
└──────────────────────────────────────────────┘
```

---

## Development Guide

### Building a Custom Client

**1. Add SwiftFUP Dependency:**

```kotlin
// build.gradle.kts
dependencies {
    implementation("org.jire.swiftfup:client:3.7.1")
    implementation("io.netty:netty-handler:4.2.2.Final")
    implementation("it.unimi.dsi:fastutil:8.5.15")
}
```

**2. Implement FileStore:**

```java
public class MyFileStore implements FileStore {

    @Override
    public FileIndex getIndex(int index) {
        return new MyFileIndex(index);
    }
}

public class MyFileIndex implements FileIndex {

    @Override
    public byte[] getFile(int file) {
        // Read from disk
        return Files.readAllBytes(
            Paths.get("cache/" + file + ".dat")
        );
    }

    @Override
    public void writeFile(int file, byte[] data) {
        // Write to disk
        Files.write(
            Paths.get("cache/" + file + ".dat"),
            data
        );
    }
}
```

**3. Implement FileDecompressedListener:**

```java
public class MyListener implements FileDecompressedListener {

    @Override
    public void onFileDecompressed(int index, int file, byte[] data) {
        System.out.println("File " + file + " in index " + index +
                          " decompressed (" + data.length + " bytes)");
    }
}
```

**4. Use SwiftFUP:**

```java
MyFileStore fileStore = new MyFileStore();
MyListener listener = new MyListener();

SwiftFUP swiftFUP = SwiftFUP.create(fileStore, listener);
swiftFUP.initializeFileRequests();
swiftFUP.initializeFileClient(
    FileClientGroups.ONE_THREAD,
    null, null,
    new InetSocketAddress("localhost", 43595)
);
swiftFUP.startAutoProcessor();

// Request files
swiftFUP.getFileRequests().filePair(0, 100).thenAccept(response -> {
    System.out.println("File loaded: " + response.getData().length + " bytes");
});
```

### Running a Local Server

**1. Obtain Cache Files:**
```bash
# Download from official OSRS client or use existing cache
cp -r ~/.runelite/cache swiftfup/server/cache
```

**2. Start Server:**
```bash
cd swiftfup/server
./gradlew run
```

**3. Test Connection:**
```bash
# Use netcat to test
echo -en '\x00\x00\x03' | nc localhost 43595 | hexdump -C
```

### Debugging

**Enable Debug Logging:**

```kotlin
// Server: Main.kt
ResourceLeakDetector.setLevel(ResourceLeakDetector.Level.PARANOID)
```

```java
// Client: SwiftFUP.java
System.setProperty("io.netty.leakDetectionLevel", "paranoid");
```

**Log Packet I/O:**

Add logging handlers to pipeline:
```kotlin
pipeline.addFirst("logger", LoggingHandler(LogLevel.INFO))
```

**Common Issues:**

**1. Version Mismatch:**
```
Handshake failed: version mismatch (client=3, server=2)
```
Solution: Ensure client and server use same protocol version.

**2. CRC Mismatch:**
```
CRC mismatch for file 12345 (expected=0xABCD, actual=0x1234)
```
Solution: Re-download cache files or rebuild checksums.

**3. Connection Refused:**
```
Connection refused: localhost/127.0.0.1:43595
```
Solution: Start server first, check port is not in use.

---

## Configuration

### Server Configuration

**JVM Options (build.gradle.kts):**

```kotlin
applicationDefaultJvmArgs = listOf(
    "-XX:-OmitStackTraceInFastThrow",  // Full stack traces
    "--enable-preview",                 // Java preview features
    "-noverify",                        // Skip verification (faster)
    "-XX:+UseZGC",                      // ZGC garbage collector
    "-Xms1g",                           // 1GB initial heap
    "-XX:CompileThreshold=1500",        // JIT threshold
    "-XX:+UseStringDeduplication",      // Reduce string memory
    "-XX:AutoBoxCacheMax=65535"        // Cache boxed integers
)
```

**Network Configuration:**

```kotlin
// FileServer.kt
.option(ChannelOption.SO_BACKLOG, 128)
.childOption(ChannelOption.TCP_NODELAY, true)
.childOption(ChannelOption.SO_KEEPALIVE, true)
.childOption(ChannelOption.WRITE_BUFFER_WATER_MARK,
    WriteBufferWaterMark(2 * 1024 * 1024, 32 * 1024 * 1024))
```

- **SO_BACKLOG:** 128 pending connections
- **TCP_NODELAY:** Disable Nagle's algorithm (low latency)
- **SO_KEEPALIVE:** Keep connections alive
- **Write Buffer:** 2MB low mark, 32MB high mark

### Client Configuration

**FileClientGroups:**

```java
// ONE_THREAD - Single event loop thread (recommended)
FileClientGroups.ONE_THREAD

// MANY_THREADS - 2 × CPU cores
FileClientGroups.MANY_THREADS
```

**AutoProcessor Modes:**

```java
// FAST - 20ms sleep between processing
AutoProcessors.FAST

// SLOW - 100ms sleep between processing
AutoProcessors.SLOW
```

**Reconnection Settings:**

```java
// FileClient.java
private static final long INITIAL_RECONNECT_DELAY = 5000L;  // 5 seconds
private static final long MAX_RECONNECT_DELAY = 30000L;     // 30 seconds

// Exponential backoff: 5s → 10s → 20s → 30s (max)
```

**Request Queue Capacity:**

```java
// Default: 524,288 (2^19, max file count)
int expectedRequests = 524_288;

// Custom capacity
swiftFUP.initializeFileRequests(
    1_000_000,  // Larger capacity
    false,      // Don't ignore checksums
    fileStore,
    listener
);
```

---

## Performance Optimization

### Server Optimizations

**1. Pre-Encoded Responses:**
- All responses encoded at startup
- Direct ByteBufs allocated
- Zero-copy transfer via Netty

**2. Memory Storage:**
- All files kept in memory
- No disk I/O during serving
- Fast HashMap lookup (fastutil Int2ObjectOpenHashMap)

**3. I/O Multiplexing:**
- io_uring (Linux 5.1+) for best performance
- Epoll (Linux)
- Kqueue (macOS/BSD)
- NIO fallback

**4. Write Buffering:**
- 2MB low watermark
- 32MB high watermark
- Prevents memory exhaustion on slow clients

**5. Connection Pooling:**
- Keep-alive connections
- 120-second idle timeout
- Reuse TCP connections

### Client Optimizations

**1. Lock-Free Queues:**
- MPSC queues from JCTools
- Wait-free enqueue
- Efficient dequeue

**2. Disk Caching:**
- CRC32 validation
- Skip redundant downloads
- FileStore integration

**3. Pooled Buffers:**
- Reuse ByteBufs
- Reduce GC pressure
- PooledByteBufAllocator

**4. Async Processing:**
- CompletableFuture API
- Background AutoProcessor
- Non-blocking requests

**5. Batch Processing:**
- Process multiple requests per cycle
- Amortize context switching
- FAST mode: 20ms sleep, SLOW mode: 100ms sleep

### Performance Metrics

**Typical Latencies:**

| Operation | Time |
|-----------|------|
| Cache load (server startup) | 2-5 seconds |
| Checksum generation | 1-3 seconds |
| Single file request (cached) | 0.1-0.5ms |
| Single file request (uncached) | 1-5ms |
| Handshake | 1-10ms |
| Full cache download (10,000 files) | 10-30 seconds |

**Throughput:**

- Single client: ~5,000-10,000 requests/sec
- Multiple clients: Limited by network bandwidth
- Memory usage: ~200-500MB (server with full cache)

---

## Deployment

### Production Server Setup

**1. Hardware Requirements:**
- CPU: 2+ cores
- RAM: 2GB minimum, 4GB recommended
- Disk: SSD for cache storage
- Network: 1 Gbps NIC

**2. Operating System:**
- Linux (recommended for io_uring support)
- Ubuntu 22.04+ or similar
- Kernel 5.1+ for io_uring

**3. JDK Installation:**
```bash
# Install JDK 21
sudo apt update
sudo apt install openjdk-21-jdk
```

**4. Build Server:**
```bash
./gradlew :server:build
```

**5. Deploy JAR:**
```bash
# Copy to server
scp server/build/libs/SwiftFUP-server-3.7.1.jar user@server:/opt/swiftfup/

# Copy cache
rsync -av cache/ user@server:/opt/swiftfup/cache/
```

**6. Create Systemd Service:**

File: `/etc/systemd/system/swiftfup.service`

```ini
[Unit]
Description=SwiftFUP Cache Server
After=network.target

[Service]
Type=simple
User=swiftfup
WorkingDirectory=/opt/swiftfup
ExecStart=/usr/bin/java \
    -XX:+UseZGC \
    -Xms2g -Xmx2g \
    -jar SwiftFUP-server-3.7.1.jar \
    cache 43595
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**7. Start Service:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable swiftfup
sudo systemctl start swiftfup
sudo systemctl status swiftfup
```

### Firewall Configuration

```bash
# Allow SwiftFUP port
sudo ufw allow 43595/tcp

# Check status
sudo ufw status
```

### Load Balancing

**HAProxy Configuration:**

```
frontend swiftfup_frontend
    bind *:43595
    mode tcp
    default_backend swiftfup_backend

backend swiftfup_backend
    mode tcp
    balance roundrobin
    server server1 10.0.0.1:43595 check
    server server2 10.0.0.2:43595 check
    server server3 10.0.0.3:43595 check
```

### Monitoring

**Log Monitoring:**
```bash
# View logs
journalctl -u swiftfup -f

# Check for errors
journalctl -u swiftfup | grep ERROR
```

**Performance Monitoring:**
```bash
# JVM metrics
jstat -gc <pid> 1000

# Network connections
netstat -an | grep 43595

# CPU/Memory
top -p <pid>
```

**Metrics to Track:**
- Active connections
- Requests per second
- Memory usage
- GC frequency
- Response times

### High Availability

**Setup Multiple Servers:**
1. Deploy SwiftFUP to multiple hosts
2. Configure client with multiple addresses:

```java
swiftFUP.initializeFileClient(
    FileClientGroups.ONE_THREAD,
    null, null,
    new InetSocketAddress("server1.example.com", 43595),
    new InetSocketAddress("server2.example.com", 43595),
    new InetSocketAddress("server3.example.com", 43595)
);
```

3. Client auto-fails over on connection loss

**Health Checks:**
```bash
# Simple TCP check
nc -zv server.example.com 43595

# Handshake check
echo -en '\x00\x00\x03' | nc server.example.com 43595 | hexdump -C
```

---

## Troubleshooting

### Common Issues

**1. Server Won't Start**
```
Error: Could not find or load main class org.jire.swiftfup.server.Main
```
Solution:
```bash
# Rebuild
./gradlew :server:clean :server:build

# Check JAR contents
jar tf server/build/libs/SwiftFUP-server-3.7.1.jar | grep Main
```

**2. Port Already in Use**
```
java.net.BindException: Address already in use
```
Solution:
```bash
# Find process using port
lsof -i :43595

# Kill process
kill -9 <PID>
```

**3. Cache Files Not Found**
```
Error loading cache: File not found
```
Solution:
- Ensure cache files exist in specified directory
- Check file permissions: `chmod -R 755 cache/`
- Verify cache structure: `ls -R cache/`

**4. Client Connection Timeout**
```
Connection timeout after 120 seconds
```
Solution:
- Verify server is running: `systemctl status swiftfup`
- Check firewall: `sudo ufw status`
- Test connectivity: `nc -zv server.example.com 43595`

**5. Out of Memory**
```
java.lang.OutOfMemoryError: Java heap space
```
Solution:
- Increase heap size: `-Xmx4g`
- Use ZGC: `-XX:+UseZGC`
- Monitor memory: `jstat -gc <pid>`

---

## Additional Resources

### Documentation Links

- **Official Repository:** https://github.com/Jire/SwiftFUP
- **rs-cache-library:** https://github.com/Displee/rs-cache-library
- **Netty Guide:** https://netty.io/wiki/user-guide.html
- **Fastutil:** http://fastutil.di.unimi.it/

### Related Projects

- **Tarnish:** RuneScape private server (see INTERNAL_DOCS.md)
- **RuneLite:** OSRS client (https://runelite.net/)

---

## Appendix

### File Locations Reference

**Server:**
- Entry point: `server/src/main/kotlin/org/jire/swiftfup/server/Main.kt`
- File server: `server/src/main/kotlin/org/jire/swiftfup/server/FileServer.kt`
- Responses: `server/src/main/kotlin/org/jire/swiftfup/server/FileResponses.kt`
- Cache path: `server/cache/` (default)

**Client:**
- Facade: `client/src/main/java/org/jire/swiftfup/client/SwiftFUP.java`
- Network: `client/src/main/java/org/jire/swiftfup/client/FileClient.java`
- Requests: `client/src/main/java/org/jire/swiftfup/client/FileRequests.java`

### Protocol Constants

| Constant | Value | Description |
|----------|-------|-------------|
| VERSION | 3 | Protocol version |
| DEFAULT_PORT | 43595 | Default server port |
| HANDSHAKE_SUCCESS | 0 | Handshake success status |
| HANDSHAKE_MISMATCH | 1 | Version mismatch status |
| CHECKSUMS_INDEX | 31 | Checksum file index |
| CHECKSUMS_ARCHIVE | 524287 | Checksum file archive |
| MAX_INDEX | 31 | Maximum index (5 bits) |
| MAX_ARCHIVE | 524287 | Maximum archive (19 bits) |
| IDLE_TIMEOUT | 120 | Connection idle timeout (seconds) |

---

**End of Internal Documentation**

*Last Updated: 2025-12-26*
*SwiftFUP Version: 3.7.1*
