## Known bugs

The following list is a collection of corner cases that are known to fail with some specific compilers. These bugs don't have corresponding issues either because I'm not sure what is the right behaviour anyway, or because the bug is fixed in a more recent version of the problematic compiler, and I don't feel like fixing it in the older versions.

### Brace-initialization

The following sample does not compile with GCC, the call to `explicit_vs_implicit_brace_init` is considered ambiguous:

```cpp
struct BraceInit { BraceInit() = default; };
struct ExplicitBraceInit { explicit ExplicitBraceInit() = default; };

constexpr int explicit_vs_implicit_brace_init(cruft::tight_pair<ExplicitBraceInit, ExplicitBraceInit>) { return 1; }
constexpr int explicit_vs_implicit_brace_init(cruft::tight_pair<BraceInit, BraceInit>) { return 2; }

// ERROR: ambiguous with GCC
explicit_vs_implicit_brace_init({{}, {}});
```

Clang and MSVC both pick the second overload.
