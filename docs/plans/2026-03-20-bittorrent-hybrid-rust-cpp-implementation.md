# BitTorrent Hybrid Rust/C++ Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add a Rust-backed BitTorrent protocol codec layer to aria2 while keeping the existing C++ runtime, transport, and scheduling model in place.

**Architecture:** C++ continues to own sockets, peer lifecycles, scheduler state, and download orchestration. Rust is introduced as a narrow static library that owns binary protocol parsing, validation, and encoding for UDP tracker packets first, then BitTorrent handshake and peer messages, and finally extension payloads. The integration boundary is a small C ABI with POD-style request/response structs.

**Tech Stack:** C++11, autotools/libtool, cppunit, Rust static library crate, C ABI FFI

---

### Task 1: Add Rust build scaffolding and a minimal FFI smoke test

**Files:**
- Create: `rust/Cargo.toml`
- Create: `rust/src/lib.rs`
- Create: `src/rustffi/RustBtCodecFFI.h`
- Create: `src/rustffi/RustBtCodecFFI.cc`
- Create: `test/RustBtCodecFFITest.cc`
- Modify: `configure.ac`
- Modify: `src/Makefile.am`
- Modify: `test/Makefile.am`

**Step 1: Write the failing test**

```cpp
#include <cppunit/extensions/HelperMacros.h>
#include "rustffi/RustBtCodecFFI.h"

class RustBtCodecFFITest : public CppUnit::TestFixture {
  CPPUNIT_TEST_SUITE(RustBtCodecFFITest);
  CPPUNIT_TEST(testRustCodecVersion);
  CPPUNIT_TEST_SUITE_END();

public:
  void testRustCodecVersion()
  {
    CPPUNIT_ASSERT(rust_bt_codec_version() > 0);
  }
};
```

**Step 2: Run test to verify it fails**

Run: `make check TESTS=aria2c`
Expected: FAIL with missing Rust FFI symbols or missing source/header references.

**Step 3: Write minimal implementation**

```rust
#[no_mangle]
pub extern "C" fn rust_bt_codec_version() -> u32 {
    1
}
```

```cpp
extern "C" uint32_t rust_bt_codec_version();
```

Add the build glue needed so autotools builds the Rust static library and links it into `libaria2` or the test binary.

**Step 4: Run test to verify it passes**

Run: `make check TESTS=aria2c`
Expected: PASS for `RustBtCodecFFITest::testRustCodecVersion`.

**Step 5: Commit**

```bash
git add rust/Cargo.toml rust/src/lib.rs src/rustffi/RustBtCodecFFI.h src/rustffi/RustBtCodecFFI.cc test/RustBtCodecFFITest.cc configure.ac src/Makefile.am test/Makefile.am
git commit -m "build: add Rust BitTorrent codec scaffolding"
```

### Task 2: Move UDP tracker packet codecs into Rust

**Files:**
- Create: `rust/src/udp_tracker.rs`
- Modify: `rust/src/lib.rs`
- Modify: `src/rustffi/RustBtCodecFFI.h`
- Modify: `src/rustffi/RustBtCodecFFI.cc`
- Modify: `src/UDPTrackerClient.cc`
- Modify: `src/UDPTrackerRequest.h`
- Test: `test/UDPTrackerClientTest.cc`
- Test: `test/RustBtCodecFFITest.cc`

**Step 1: Write the failing test**

Add a focused C++ FFI test for decoding a known announce reply and, separately, extend `test/UDPTrackerClientTest.cc` so one case still expects the same peer list and interval after the parser path is switched to Rust.

```cpp
void testDecodeAnnounceReplyThroughRust()
{
  unsigned char payload[] = {/* known tracker announce reply bytes */};
  RustUdpTrackerReply out;
  auto rv = rust_udp_tracker_decode_announce(payload, sizeof(payload), &out);
  CPPUNIT_ASSERT_EQUAL(0, rv);
  CPPUNIT_ASSERT_EQUAL(1800, (int)out.interval);
}
```

**Step 2: Run test to verify it fails**

Run: `make check TESTS=aria2c`
Expected: FAIL because the Rust UDP tracker decode functions and structs do not exist yet.

**Step 3: Write minimal implementation**

```rust
#[repr(C)]
pub struct RustUdpTrackerReply {
    pub action: u32,
    pub transaction_id: u32,
    pub interval: u32,
    pub leechers: u32,
    pub seeders: u32,
}

#[no_mangle]
pub extern "C" fn rust_udp_tracker_decode_announce(
    data: *const u8,
    len: usize,
    out: *mut RustUdpTrackerReply,
) -> i32 {
    // parse and validate packet, return 0 on success
    0
}
```

Then switch `src/UDPTrackerClient.cc` to call the Rust codec for connect/announce/error packet parsing while keeping current retry, cache, and logging behavior in C++.

**Step 4: Run test to verify it passes**

Run: `make check TESTS=aria2c`
Expected: PASS for `UDPTrackerClientTest.cc` and the new Rust FFI decode test.

**Step 5: Commit**

```bash
git add rust/src/udp_tracker.rs rust/src/lib.rs src/rustffi/RustBtCodecFFI.h src/rustffi/RustBtCodecFFI.cc src/UDPTrackerClient.cc src/UDPTrackerRequest.h test/UDPTrackerClientTest.cc test/RustBtCodecFFITest.cc
git commit -m "feat: move UDP tracker codecs to Rust"
```

### Task 3: Move BitTorrent handshake parsing and encoding into Rust

**Files:**
- Create: `rust/src/bt_handshake.rs`
- Modify: `rust/src/lib.rs`
- Modify: `src/rustffi/RustBtCodecFFI.h`
- Modify: `src/rustffi/RustBtCodecFFI.cc`
- Modify: `src/BtHandshakeMessage.cc`
- Modify: `src/BtHandshakeMessageValidator.cc`
- Test: `test/BtHandshakeMessageTest.cc`
- Test: `test/RustBtCodecFFITest.cc`

**Step 1: Write the failing test**

Add a Rust-FFI-level handshake round-trip test and extend `test/BtHandshakeMessageTest.cc` with at least one malformed-length and one valid-round-trip case that must continue to pass through the migrated code path.

```cpp
void testDecodeHandshakeThroughRust()
{
  unsigned char payload[] = {/* valid handshake bytes */};
  RustBtHandshake out;
  auto rv = rust_bt_decode_handshake(payload, sizeof(payload), &out);
  CPPUNIT_ASSERT_EQUAL(0, rv);
  CPPUNIT_ASSERT_EQUAL(20, (int)out.peer_id_length);
}
```

**Step 2: Run test to verify it fails**

Run: `make check TESTS=aria2c`
Expected: FAIL because handshake FFI types and functions are not implemented.

**Step 3: Write minimal implementation**

```rust
#[repr(C)]
pub struct RustBtHandshake {
    pub reserved: [u8; 8],
    pub info_hash: [u8; 20],
    pub peer_id: [u8; 20],
    pub peer_id_length: u32,
}

#[no_mangle]
pub extern "C" fn rust_bt_decode_handshake(
    data: *const u8,
    len: usize,
    out: *mut RustBtHandshake,
) -> i32 {
    0
}
```

Then update `src/BtHandshakeMessage.cc` and `src/BtHandshakeMessageValidator.cc` to use the Rust decoder/encoder while preserving existing public behavior.

**Step 4: Run test to verify it passes**

Run: `make check TESTS=aria2c`
Expected: PASS for `BtHandshakeMessageTest.cc` and the new FFI handshake tests.

**Step 5: Commit**

```bash
git add rust/src/bt_handshake.rs rust/src/lib.rs src/rustffi/RustBtCodecFFI.h src/rustffi/RustBtCodecFFI.cc src/BtHandshakeMessage.cc src/BtHandshakeMessageValidator.cc test/BtHandshakeMessageTest.cc test/RustBtCodecFFITest.cc
git commit -m "feat: move BitTorrent handshake codec to Rust"
```

### Task 4: Move core peer message codecs into Rust

**Files:**
- Create: `rust/src/bt_messages.rs`
- Modify: `rust/src/lib.rs`
- Modify: `src/rustffi/RustBtCodecFFI.h`
- Modify: `src/rustffi/RustBtCodecFFI.cc`
- Modify: `src/DefaultBtMessageFactory.cc`
- Modify: `src/DefaultBtMessageReceiver.cc`
- Modify: `src/BtBitfieldMessage.cc`
- Modify: `src/BtBitfieldMessageValidator.cc`
- Modify: `src/BtHaveMessage.cc`
- Modify: `src/BtRequestMessage.cc`
- Modify: `src/BtPieceMessage.cc`
- Modify: `src/BtCancelMessage.cc`
- Modify: `src/BtPortMessage.cc`
- Test: `test/BtBitfieldMessageTest.cc`
- Test: `test/BtHaveMessageTest.cc`
- Test: `test/BtRequestMessageTest.cc`
- Test: `test/BtPieceMessageTest.cc`
- Test: `test/BtCancelMessageTest.cc`
- Test: `test/BtPortMessageTest.cc`
- Test: `test/RustBtCodecFFITest.cc`

**Step 1: Write the failing test**

Add one FFI-level decode test per message shape and preserve/extend the existing C++ tests so they validate the same fields after the Rust-backed decoder is introduced.

```cpp
void testDecodeHaveMessageThroughRust()
{
  unsigned char payload[] = {0, 0, 0, 5, 4, 0, 0, 0, 9};
  RustBtMessage out;
  auto rv = rust_bt_decode_message(payload, sizeof(payload), &out);
  CPPUNIT_ASSERT_EQUAL(0, rv);
  CPPUNIT_ASSERT_EQUAL(4, (int)out.id);
  CPPUNIT_ASSERT_EQUAL(9, (int)out.piece_index);
}
```

**Step 2: Run test to verify it fails**

Run: `make check TESTS=aria2c`
Expected: FAIL because the generic peer-message decoder is not implemented.

**Step 3: Write minimal implementation**

```rust
#[repr(C)]
pub struct RustBtMessage {
    pub id: u8,
    pub piece_index: u32,
    pub begin: u32,
    pub length: u32,
}

#[no_mangle]
pub extern "C" fn rust_bt_decode_message(
    data: *const u8,
    len: usize,
    out: *mut RustBtMessage,
) -> i32 {
    0
}
```

Integrate the Rust decoder into `src/DefaultBtMessageReceiver.cc` and `src/DefaultBtMessageFactory.cc`, keeping existing C++ message objects as the runtime-facing abstraction.

**Step 4: Run test to verify it passes**

Run: `make check TESTS=aria2c`
Expected: PASS for the targeted BitTorrent message tests and the FFI tests.

**Step 5: Commit**

```bash
git add rust/src/bt_messages.rs rust/src/lib.rs src/rustffi/RustBtCodecFFI.h src/rustffi/RustBtCodecFFI.cc src/DefaultBtMessageFactory.cc src/DefaultBtMessageReceiver.cc src/BtBitfieldMessage.cc src/BtBitfieldMessageValidator.cc src/BtHaveMessage.cc src/BtRequestMessage.cc src/BtPieceMessage.cc src/BtCancelMessage.cc src/BtPortMessage.cc test/BtBitfieldMessageTest.cc test/BtHaveMessageTest.cc test/BtRequestMessageTest.cc test/BtPieceMessageTest.cc test/BtCancelMessageTest.cc test/BtPortMessageTest.cc test/RustBtCodecFFITest.cc
git commit -m "feat: move core BitTorrent peer message codecs to Rust"
```

### Task 5: Move extension payload parsing into Rust

**Files:**
- Create: `rust/src/bencode.rs`
- Create: `rust/src/bt_extensions.rs`
- Modify: `rust/src/lib.rs`
- Modify: `src/rustffi/RustBtCodecFFI.h`
- Modify: `src/rustffi/RustBtCodecFFI.cc`
- Modify: `src/BtExtendedMessage.cc`
- Modify: `src/UTMetadataRequestExtensionMessage.cc`
- Modify: `src/UTMetadataDataExtensionMessage.cc`
- Modify: `src/UTMetadataRejectExtensionMessage.cc`
- Test: `test/BtExtendedMessageTest.cc`
- Test: `test/UTMetadataRequestExtensionMessageTest.cc`
- Test: `test/UTMetadataDataExtensionMessageTest.cc`
- Test: `test/UTMetadataRejectExtensionMessageTest.cc`
- Test: `test/UTMetadataRequestFactoryTest.cc`
- Test: `test/UTPexExtensionMessageTest.cc`
- Test: `test/ValueBaseBencodeParserTest.cc`
- Test: `test/RustBtCodecFFITest.cc`

**Step 1: Write the failing test**

Add an FFI test for decoding a valid extension handshake or `ut_metadata` payload and extend existing extension tests with malformed bencode coverage that must produce a stable Rust error code.

```cpp
void testDecodeUtMetadataRequestThroughRust()
{
  unsigned char payload[] = {/* extension payload bytes */};
  RustBtExtensionMessage out;
  auto rv = rust_bt_decode_extension(payload, sizeof(payload), &out);
  CPPUNIT_ASSERT_EQUAL(0, rv);
  CPPUNIT_ASSERT_EQUAL(0, (int)out.msg_type);
}
```

**Step 2: Run test to verify it fails**

Run: `make check TESTS=aria2c`
Expected: FAIL because the Rust bencode and extension parser does not exist yet.

**Step 3: Write minimal implementation**

```rust
#[no_mangle]
pub extern "C" fn rust_bt_decode_extension(
    data: *const u8,
    len: usize,
    out: *mut RustBtExtensionMessage,
) -> i32 {
    0
}
```

Use a Rust bencode parser for extension payloads, then keep C++ responsible for dispatch, peer policy, and message-queue side effects.

**Step 4: Run test to verify it passes**

Run: `make check TESTS=aria2c`
Expected: PASS for the targeted extension tests and the new FFI-level extension tests.

**Step 5: Commit**

```bash
git add rust/src/bencode.rs rust/src/bt_extensions.rs rust/src/lib.rs src/rustffi/RustBtCodecFFI.h src/rustffi/RustBtCodecFFI.cc src/BtExtendedMessage.cc src/UTMetadataRequestExtensionMessage.cc src/UTMetadataDataExtensionMessage.cc src/UTMetadataRejectExtensionMessage.cc test/BtExtendedMessageTest.cc test/UTMetadataRequestExtensionMessageTest.cc test/UTMetadataDataExtensionMessageTest.cc test/UTMetadataRejectExtensionMessageTest.cc test/UTMetadataRequestFactoryTest.cc test/UTPexExtensionMessageTest.cc test/ValueBaseBencodeParserTest.cc test/RustBtCodecFFITest.cc
git commit -m "feat: move BitTorrent extension payload parsing to Rust"
```

### Task 6: Final verification, docs, and cleanup

**Files:**
- Modify: `README.rst`
- Modify: `docs/plans/2026-03-20-bittorrent-hybrid-rust-cpp-design.md`
- Modify: `docs/plans/2026-03-20-bittorrent-hybrid-rust-cpp-implementation.md`
- Modify: any touched build files if verification reveals gaps

**Step 1: Write the failing test**

There is no new product test here. Instead, write a short checklist in the implementation plan and use it as the failure gate:

```text
- Rust crate builds from a clean checkout
- Targeted BitTorrent and UDP tracker tests pass
- Full test suite still passes for enabled features
- README documents the new Rust build requirement
```

**Step 2: Run verification to identify failures**

Run: `cargo test --manifest-path rust/Cargo.toml`
Expected: PASS

Run: `make check TESTS=aria2c`
Expected: PASS

If the full suite is too slow, run the targeted cppunit binary and then a broader `make check` before finishing.

**Step 3: Write minimal implementation**

Update docs and build notes only as needed. Do not expand scope beyond documenting the Rust requirement and any needed configure/build steps.

```rst
aria2 now includes a Rust static library for BitTorrent protocol codecs.
Rust is required when BitTorrent support is enabled in builds that include the hybrid codec path.
```

**Step 4: Run verification again**

Run: `cargo test --manifest-path rust/Cargo.toml && make check TESTS=aria2c`
Expected: PASS

**Step 5: Commit**

```bash
git add README.rst docs/plans/2026-03-20-bittorrent-hybrid-rust-cpp-design.md docs/plans/2026-03-20-bittorrent-hybrid-rust-cpp-implementation.md configure.ac src/Makefile.am test/Makefile.am rust src test
git commit -m "docs: document hybrid Rust BitTorrent codec integration"
```
