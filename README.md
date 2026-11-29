# homebrew-safe-c

Homebrew tap for [Safe C](https://github.com/cs01/llvm-project/tree/safe-c): clang with `-fsafe-c`, a borrow checker and bounds checks for C.

```sh
brew install cs01/safe-c/safe-c
safecc hello.c
```

`safecc` is `clang -fsafe-c` with the Safe C standard library headers and the macOS SDK set up. Prebuilt for macOS arm64 and Linux x86_64.
