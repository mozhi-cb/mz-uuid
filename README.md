# mz_uuid

RFC 4122 UUID v4 generation and helpers for Mozhi — no dependencies.
Randomness comes exclusively from `hash.random_bytes(16)`, with the RFC
4122 version nibble (`4`) and variant bits (`10xx`) applied arithmetically.
Output is canonical lowercase `8-4-4-4-12` hex.

Every function validates its arguments first and returns a structured
`{ok: false, error: "..."}` result for invalid input, so no call can
abort the interpreter.

## Install

```
mz i github:mozhi-cb/mz_uuid@v1.0.0
```

## Quick start

```
import mz_uuid

echo(mz_uuid.uuid_v4())                       // e.g. "0b1e6c52-1a24-4b71-9c3f-..."
echo(mz_uuid.is_uuid(mz_uuid.uuid_v4()))      // true
echo(mz_uuid.nil_uuid())                      // "00000000-0000-0000-0000-000000000000"
echo(mz_uuid.short_id(12))                    // URL-safe 12-char token
echo(mz_uuid.uuid_to_urn(mz_uuid.uuid_v4()).value)  // "urn:uuid:..."
echo(len(mz_uuid.batch_uuids(5)))             // 5
```

Run the bundled demo:

```
mozhi run examples/demo.mz
```

## API

Functions are listed in non-decreasing name-length order. Predicate
functions return `false` for any invalid input; all other functions
return `{ok: false, error: "<fn>: <specific message>"}` when an argument
is invalid, and their plain value when the input is valid.

- `is_uuid(s)` — predicate. `true` when `s` is a canonical lowercase
  RFC 4122 UUID string: 36 characters, hyphens at 8/13/18/23, lowercase
  hex elsewhere, a version nibble 1..5 at position 14, and a variant
  nibble 8/9/a/b at position 19. Returns `false` for non-strings and
  for the all-zero nil UUID (a reserved sentinel, not an RFC variant).
- `uuid_v4()` — generate a random version-4 UUID string. Two calls in a
  row never produce a guaranteed-different pair by contract, but the
  122 random bits make collisions practically impossible.
- `nil_uuid()` — return the nil UUID
  `"00000000-0000-0000-0000-000000000000"`.
- `short_id(n)` — return a URL-safe token of exactly `n` characters
  (1..1024) drawn from `A-Za-z0-9-_` via `hash.random_bytes`. Mapping a
  byte modulo 64 gives a slight alphabet bias, which is fine for
  non-cryptographic identifiers.
- `batch_uuids(n)` — return an array of `n` (1..1000) fresh UUID v4
  strings.
- `uuid_to_urn(s)` — validate `s` as a UUID string and return
  `{ok: true, value: "urn:uuid:" + s}` per RFC 8141 naming; invalid
  input returns `{ok: false, ...}`.

## Testing

```
mozhi test
```

Random output is never asserted by value: tests check lengths, hyphen
positions, the version/variant nibbles, alphabet membership, and one
invalid-input case per rejection path; they finish with
`mz_uuid: all tests passed`.

## License

MIT — Copyright (c) 2026 mozhi-cb
