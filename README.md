# ML-DSA (FIPS 204) in Go: evaluation target

> **Evaluation copy. Do not use in production.**
>
> This repository is a modified, standalone copy of the ML-DSA implementation
> in the Go 1.27.4 standard library (`crypto/mldsa` and
> `crypto/internal/fips140/mldsa`), published as a target for evaluating
> security and formal verification tools. Source files have been changed from
> the original. It is not affiliated with or endorsed by the Go project.

## Layout

- `mldsa.go`, `impl.go`: the public API (from `crypto/mldsa`).
- `internal/mldsa/`: the implementation (from `crypto/internal/fips140/mldsa`).
- `internal/wycheproof/`: the Wycheproof test-vector loader and the ML-DSA
  vector files (from `github.com/C2SP/wycheproof`, Apache-2.0; see
  `internal/wycheproof/testvectors_v1/LICENSE`).

Changes made to build outside the Go tree: internal imports are replaced by
their public equivalents (`crypto/sha3`, `crypto/subtle`, `crypto/rand`,
`encoding/binary`), the FIPS 140-3 module hooks are removed, and the test
vectors are embedded instead of downloaded.

## Running the tests

Requires Go 1.27 or later.

```sh
go test ./...
```

## License

The Go source is under the Go project's BSD-style license (`LICENSE`).
