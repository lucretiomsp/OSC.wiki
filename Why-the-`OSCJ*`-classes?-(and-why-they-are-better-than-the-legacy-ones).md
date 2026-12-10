Why the `OSCJ*` classes? (and why they are better than the legacy ones)

The project now ships two OSC APIs side by side:

| | Legacy API | JUCE-style API |
|---|---|---|
| Packages | `OSC`, `OSC-Tests` | `OSC-JUCEStyle`, `OSC-JUCEStyle-Tests` |
| Main classes | `OSCMessage`, `OSCBundle`, `OSCServer`, `OSCParser` | `OSCJMessage`, `OSCJBundle`, `OSCJSender`, `OSCJReceiver`, `OSCJDecoder`, `OSCJEncoder` |
| Model | arrays + extension methods on core classes | real objects with a small, explicit protocol |

The `OSCJ` prefix means both can be loaded in the same image with no clash. The legacy classes are untouched, and the default Metacello group still loads only them. Nothing breaks for existing users.

## The problem with the legacy design

1. **Messages are untyped arrays.** A message is `{'/foo' . 1000 . 'hello' . 1.5}`. The address is just "the first element", and `OSCServer` hands you raw arrays (`eachMessageArray first`, `at: 2`). There is no `address`, `arguments` or `argumentAt:`, so every user re-implements that.
2. **Type is guessed from the Smalltalk class.** The wire type comes from extension methods on `SmallInteger`, `Float`, `String`, `Symbol`, `Boolean` and so on (`printTypeOnOSCStream:`). So you can't say "send this as int32 and not float", and large integers, `Float` precision (OSC `f` is 32-bit) and blobs depend on the receiver's class. The core classes are also polluted with OSC code.
3. **Encoding and decoding are not symmetric.** `OSCParser` returns arrays, so type information is lost on the way in (a `Float` could have come from `f` or something else).
4. **Bundles are incomplete.**
   - `parseTimestamp` keeps the raw 8 bytes with the comment "should be transformed into a readable date".
   - `OSCBundle` always stamps `now + 50 ms` (hard-coded for SuperCollider). You can't choose the time tag.
5. **No address-pattern matching.** OSC 1.0 defines `?`, `*`, `[abc]`, `{foo,bar}`. The legacy server delivers everything to a single two-argument callback, and you filter by hand.
6. **Weak receiver.**
   - One block of the form `[:address :value | ...]`, which only gets the first argument. Earlier versions even dropped the rest.
   - A shared 2048-byte buffer and a `SharedQueue` nobody has to drain.
   - No listeners, no per-address handlers, no choice of delivery thread.
   - No `disconnect`: only `terminate`.
7. **Error handling is partial.** The parser has `OSCParseError`, but sending and connecting mostly raise generic errors (`self error:`), and failures in the UDP process are easy to lose.
8. **Misspelt API kept for compatibility** (`messageCalback:`), a sign the surface grew organically.

## What the `OSCJ*` classes do better

### 1. Real domain objects

| Concept | Class |
|---|---|
| Address `/a/b` | `OSCJAddress` |
| Address with wildcards | `OSCJAddressPattern` |
| One typed argument | `OSCJArgument` (`int32`, `float32`, `string`, `blob`, colour) |
| RGBA colour (`r`) | `OSCJColour` |
| Time tag | `OSCJTimeTag` |
| Message / bundle | `OSCJMessage`, `OSCJBundle` |

```smalltalk
message := OSCJMessage address: '/juce/fader' arguments: { 1. 0.25. 'text' }.
message addressPattern asString.
(message at: 2) float32.
```

You ask the message for its parts instead of knowing the array layout.

### 2. Explicit types on the wire

`addInt32:`, `addFloat32:`, `addString:`, `addBlob:` and `addColour:` let you choose the OSC type. Plain Smalltalk values passed to `send:arguments:` are converted by `OSCJArgument`, so no core class (`SmallInteger`, `String`...) is extended. Decoding gives back the same typed arguments, so **encode → decode round-trips** and is tested (`OSCJCodecTest`).

### 3. Separate codec

`OSCJEncoder` and `OSCJDecoder` are stand-alone. You can use them without sockets (files, tests, other transports) and test them with plain byte arrays. The decoder checks:

- packet size is a multiple of 4
- truncation and bad sizes
- missing terminators
- unknown types
- bad addresses

All of these signal a single `OSCJFormatError`.

### 4. Proper bundles and time tags

- `OSCJTimeTag` is a real object (`OSCJTimeTag now`, and so on) that you pass to `OSCJBundle timeTag:`.
- Bundles can hold messages and other bundles, and the decoder reads them back.
- Latency is your choice, not hard-coded.

### 5. OSC 1.0 address-pattern matching

`OSCJPatternMatcher` implements `?`, `*`, `[...]` (with ranges and negation) and `{a,b}`. Receivers can subscribe to `'/mixer/*/volume'` and get only matching messages.

### 6. A receiver with listeners

```smalltalk
receiver := OSCJReceiver new.
receiver connectToPort: 9001.
receiver onMessage: [ :m | ... ].                     "everything"
receiver onAddress: '/juce/rotaryknob' do: [ :m | ... ].
receiver addListener: obj forAddress: '/juce/fader'.  "obj understands oscMessageReceived:"
receiver registerFormatErrorHandler: [ :bytes | ... ].
receiver deliverOnUIThread.  "default; or deliverRealtime"
receiver disconnect.
```

- Every argument reaches your handler, not just the first.
- Malformed packets go to a handler, not into the void.
- You choose to deliver on the UI thread (safe for Morphs) or in the receive process.
- It can use an existing socket (`connectToSocket:`).
- `disconnect`, `isConnected` and `port` are there.

### 7. A sender with a predictable contract

`OSCJSender` has `connectTo:port:`, `send:`, `send:with:`, `send:arguments:` and `sendToIPAddress:...`. Every operation **answers a Boolean and does not raise**, so UI code can write `ifFalse: [ alert ]` as in the JUCE tutorial. `isConnected` and `disconnect` are there, and messages that exceed `maximumPacketSize` are refused cleanly.

### 8. Familiar to many developers

The names follow the JUCE `juce_osc` module (`OSCSender`, `OSCReceiver`, `OSCMessage`, `OSCArgument`, `OSCAddressPattern`, `OSCTimeTag`). Anyone who knows JUCE, or who follows its OSC tutorial, can use it right away. `doc/Tutorial-OSC-Sender-Receiver.md` is the Pharo port of that tutorial.

### 9. Independent and tested

- No code is shared with the legacy encoder and parser, so a bug in one can't affect the other.
- It is written from the OSC 1.0 specification and has its own tests: address and pattern matching, codec, values, and a UDP loopback test (`OSCJLoopbackTest`).

## Known trade-offs (be honest)

- Supported argument types are only `i f s b r` (as in JUCE). The legacy parser also reads `T`, `F`, `N` (true, false, nil), which `OSCJDecoder` rejects. If you need those, use the legacy API.
- It is more classes and more code (about 1,700 lines) than the legacy API, in exchange for clarity and safety.
- The legacy API is shorter for a one-off `OSCMessage example1 sendTo:...`. It stays available for that.
- It is a second API, not (yet) a replacement. A future step could deprecate the legacy classes once the `OSCJ*` ones cover SuperCollider-style use cases such as `T`/`F`/`N`.

## Summary

| Topic | Legacy | `OSCJ*` |
|---|---|---|
| Message representation | Array | `OSCJMessage` + `OSCJArgument` |
| Choose the wire type | No (inferred) | Yes |
| Core classes extended | Yes (9 extensions) | No |
| Address patterns (`* ? [] {}`) | No | Yes |
| Time tags | Fixed `now + 50 ms`, parsed as raw bytes | `OSCJTimeTag`, your choice |
| Receiver | One 2-arg callback, first value only | Listeners, per-address handlers, all arguments |
| Delivery thread | Receiving process | UI thread or realtime |
| Malformed input | `OSCParseError`, packet dropped with a trace | `OSCJFormatError` + a handler |
| Sender errors | Exceptions | Boolean results |
| `T` `F` `N` types | Yes | No |
