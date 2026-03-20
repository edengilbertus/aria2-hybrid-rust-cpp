# BitTorrent Hybrid Rust/C++ Design

## Goal

Introduce Rust into aria2's BitTorrent protocol layer while keeping the existing C++ runtime, networking, and scheduler architecture intact. The main objective is to move binary parsing, message encoding, and protocol validation into Rust first, where memory safety and stricter type handling reduce the risk of parser bugs and protocol-state corruption.

## Recommended Approach

Use a hybrid split where C++ remains the host runtime and Rust owns protocol codecs and validation.

### Keep in C++

- Socket management and transport integration, including `SocketCore`
- Event loop, timers, and readiness handling
- Peer connection lifecycle and high-level orchestration
- Disk I/O, piece storage, and scheduling
- Existing logging, retry, and failure policy decisions

### Move to Rust

- BitTorrent handshake parsing and serialization
- Length-prefixed peer message parsing and encoding
- Bitfield parsing and validation
- Extension message payload parsing and validation
- Bencode-backed metadata payload decoding for BitTorrent extensions
- UDP tracker request/response packet codecs

## Why This Split

This design gives the project the highest safety return with the lowest migration risk. The current codebase is heavily centered around C++ runtime objects and event-loop-driven control flow. Replacing that foundation first would create a broad, high-risk rewrite. By contrast, protocol parsing is a narrow, testable boundary with high defect potential and relatively low coupling to the rest of the system.

## FFI Boundary

The foreign-function boundary should be small and explicit.

- C++ passes raw byte spans and minimal scalar context into Rust
- Rust returns typed parse results or stable error values
- Rust never owns C++ runtime objects directly
- C++ keeps ownership of sockets, peers, dispatchers, and scheduler state
- Exposed ABI should use C-compatible enums, structs, integer lengths, and opaque handles only where necessary

The preferred direction is value-in, value-out. Avoid callback-heavy designs and avoid sharing object graphs across languages.

## Runtime Data Flow

### Inbound peer messages

1. C++ reads bytes from sockets using the existing buffering path.
2. When a full protocol unit may be available, C++ passes the relevant byte slice to Rust.
3. Rust parses and validates the message.
4. Rust returns a compact structured result such as handshake, keepalive, have, bitfield, request, piece, cancel, or extension payload.
5. C++ maps the returned value into existing aria2 behavior, including peer-state updates, response scheduling, and disconnect policy.

### Outbound peer messages

1. C++ determines which protocol message to send.
2. C++ calls Rust to encode the message into a byte buffer.
3. Rust returns the serialized bytes.
4. C++ writes the bytes using the existing socket and event-loop infrastructure.

### UDP tracker flow

1. C++ manages socket readiness, retries, and transaction scheduling.
2. Rust encodes connect and announce packets and decodes replies.
3. C++ applies existing policy for retries, cache updates, peer list handling, and logging.

## Ownership Model

### C++ owns

- `SocketCore` and the underlying transport lifecycle
- `Peer` and peer-session resources
- `BtRuntime`, dispatchers, queues, and command scheduling
- Piece selection, storage, and disk validation
- Retry policy, timeout policy, and operational logging

### Rust owns

- Binary protocol decoding and encoding logic
- Validation of message sizes and field ranges
- Extension payload decoding
- Bencode parsing required by BitTorrent extension payloads
- UDP tracker packet codecs

## Proposed Rust Modules

- `rust/bt_codec`: core BitTorrent peer message codecs
- `rust/bt_bencode`: safe bencode parser/writer for protocol payloads
- `rust/bt_extensions`: extension payload parsing such as `ut_metadata` and `ut_pex`
- `rust/udp_tracker_codec`: UDP tracker request/response codecs
- `src/rustffi/`: thin C++ wrappers adapting existing aria2 call sites to the Rust ABI

## Error Handling

Rust should return deterministic, policy-free errors. C++ should continue making operational decisions.

Suggested parse and validation outcomes include:

- `Incomplete`
- `InvalidLength`
- `UnknownMessage`
- `BadBencode`
- `InvalidExtensionPayload`
- `ProtocolViolation`

Expected handling model:

- Rust reports what is wrong
- C++ decides whether to buffer more data, ignore, fail the request, or drop the peer
- No Rust panic may cross the FFI boundary
- No borrowed Rust references may escape into C++
- All FFI-facing data types must remain stable and POD-style where possible

## Migration Phases

### Phase 1: UDP tracker codecs

Start with UDP tracker packet encode/decode. This is a relatively isolated protocol slice with a small message surface and clear fixtures.

### Phase 2: BitTorrent handshake and basic peer messages

Move handshake parsing, keepalive, choke, unchoke, interested, not interested, have, bitfield, request, piece, cancel, and port messages.

### Phase 3: Extension message parsing

Add extension handshake parsing and extension payload modules for metadata exchange and peer exchange.

### Phase 4: Selected protocol-state validation

Optionally move narrow validation rules into Rust where it helps correctness, while still keeping overall peer orchestration in C++.

## Testing Strategy

### Rust tests

- Unit tests for every codec
- Round-trip encode/decode tests
- Malformed input coverage
- Golden packet fixtures for tracker and peer messages
- Property-oriented tests where practical for length-prefixed and bencode parsing

### C++ tests

- Preserve current integration behavior
- Replace direct parser expectations with FFI-backed expectations where migrated
- Validate that existing peer/session flows behave identically after parser replacement

### Cross-language verification

- Shared golden payloads decoded through the Rust ABI
- Assertions against C++-visible structs and error codes
- Regression fixtures for malformed payloads that historically caused parser risk

## Build and Integration Notes

- Add a Rust static library crate to the repository
- Expose a narrow `extern "C"` interface for integration
- Link the Rust library into the existing build system incrementally
- Keep Rust dependencies small and focused during early phases
- Avoid introducing Rust ownership requirements into current C++ runtime types

## Non-Goals for the First Rewrite

- Replacing aria2's event loop
- Rewriting socket transport in Rust
- Moving piece storage or disk scheduling into Rust
- Replacing high-level peer orchestration end to end
- Performing a whole-protocol or whole-application rewrite in a single phase

## Expected Benefits

- Safer binary parsing in the most error-prone protocol paths
- Better validation boundaries for malformed or adversarial network input
- Smaller, more testable protocol modules
- Lower migration risk than a transport-first or full-runtime rewrite
- A clear path for future Rust expansion if the first phases succeed
