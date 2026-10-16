As of version 0.10.1, this crate can now compile to WASM!

For example, there is [an example](https://github.com/gyscos/zstd-rs/blob/master/zstd-safe/zstd-sys/examples/it_work.rs) in the zstd-sys repository you can compile.

First, make sure you have the `wasm32-unknown-unknown` target. If you want to try the WASM binaries locally, you will also need a runtime like wasmtime.

```bash
# Make sure you have the correct target
rustup target add wasm32-unknown-unknown

# Build the example
cargo build --target wasm32-unknown-unknown --no-default-features --example it_work

# Run the WASM binary locally using wasmtime
wasmtime target/wasm32-unknown-unknown/debug/examples/it_work.wasm --invoke test_compress
```

On macOS, you may need some extra steps before you're able to compile:

```bash
brew install llvm
export PATH="/usr/local/opt/llvm/bin/:$PATH"
export CC=/usr/local/opt/llvm/bin/clang
export AR=/usr/local/opt/llvm/bin/llvm-ar
```
## Nix

With [Nix](https://nixos.org), point the `wasm32-unknown-unknown` build to an unwrapped clang, so it is only used for the wasm target and the stdenv's hardening flags are left out. The C headers zstd needs (`limits.h`...) come from clang's resource directory, which is in a separate output:

```bash
export CC_wasm32_unknown_unknown="$(nix build --no-link --print-out-paths nixpkgs#llvmPackages_19.clang-unwrapped)/bin/clang"
export AR_wasm32_unknown_unknown="$(nix build --no-link --print-out-paths nixpkgs#llvmPackages_19.bintools-unwrapped)/bin/llvm-ar"
export CFLAGS_wasm32_unknown_unknown="-I $(nix build --no-link --print-out-paths nixpkgs#llvmPackages_19.clang-unwrapped.lib)/lib/clang/19/include"
```

Or, in a derivation, use `libcxxClang` (which provides those headers), and disable the hardening flags that make the wasm module import `env`:

```nix
CC_wasm32_unknown_unknown = "${llvmPackages.libcxxClang}/bin/clang";
AR_wasm32_unknown_unknown = "${llvmPackages.bintools-unwrapped}/bin/llvm-ar";
hardeningDisable = [ "zerocallusedregs" "stackprotector" ];
```

(From [#339](https://github.com/gyscos/zstd-rs/issues/339), thanks @bouk and @insipx.)
