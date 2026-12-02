# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.27.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Partly tested: Linux and Bazel needed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| go-unit-subset | FAIL | 14s | `go test ./pkg/bitmap/... ./pkg/buffer/... ./pkg/atomicbitops/... ./pkg/sync/... ./pkg/log/... 2>&1 \| tail -20` |
| bazel-build | FAIL | 0s | `echo Requires Linux and Bazel: master builds only with Bazel, see the upstream go branch for plain go build; exit 3` |

## What this means

gVisor is a Linux sandbox built with Bazel. On macOS, the portable Go packages were tested: `bitmap`, `atomicbitops`, `sync` and `log` pass. `buffer`, `sync/atomicptrmap` and `sync/seqatomic` depend on code that Bazel generates at build time, so they cannot build with plain `go test` on master.

## Output

<details><summary>go-unit-subset — FAIL</summary>

```text
pkg/sync/seqatomic/seqatomic_test.go:113:18: undefined: SeqAtomicTryLoadInt
# gvisor.dev/gvisor/pkg/sync/atomicptrmap [gvisor.dev/gvisor/pkg/sync/atomicptrmap.test]
pkg/sync/atomicptrmap/atomicptrmap_test.go:37:7: undefined: testAtomicPtrMap
pkg/sync/atomicptrmap/atomicptrmap_test.go:122:7: undefined: testAtomicPtrMap
pkg/sync/atomicptrmap/atomicptrmap_test.go:399:4: undefined: testAtomicPtrMap
pkg/sync/atomicptrmap/atomicptrmap_test.go:423:4: undefined: testAtomicPtrMapSharded
ok  	gvisor.dev/gvisor/pkg/bitmap	0.416s
FAIL	gvisor.dev/gvisor/pkg/buffer [build failed]
ok  	gvisor.dev/gvisor/pkg/atomicbitops	1.431s
ok  	gvisor.dev/gvisor/pkg/sync	7.414s
FAIL	gvisor.dev/gvisor/pkg/sync/atomicptrmap [build failed]
FAIL	gvisor.dev/gvisor/pkg/sync/seqatomic [build failed]
ok  	gvisor.dev/gvisor/pkg/log	0.853s
FAIL
```

</details>

<details><summary>bazel-build — FAIL</summary>

```text
Requires Linux and Bazel: master builds only with Bazel, see the upstream go branch for plain go build
```

</details>

## Not tested here

The sandbox itself (`runsc`) was not built or run: it needs a Linux host and Bazel, or the upstream `go` branch for plain Go builds. To test fully: on Linux, `make runsc` (Bazel), then `sudo runsc install` and `docker run --runtime=runsc hello-world`.

## Agent Stack guide check

`runsc install` exists (runsc/cmd/install.go).
