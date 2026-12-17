# lh-parser-spec

Liquid Haskell experiment for checking parser alternative invariants in Wrench.

Kept separate from `package.yaml` and `stack.yaml` because `liquidhaskell 0.9.8.2`
needs GHC 9.8.2 and `z3`, and does not build on GHC 9.8.4 or Stack LTS 24.65 (GHC 9.10.3).

## Build

Requires GHC 9.8.2, `cabal`, and `z3`:

```bash
cd experiments/lh-parser-spec
cabal build -w ghc-9.8.2
```

## Layout

- `src/LH/ParserSpec.hs`: reflected predicates (`noPrefixShadow`, `uniqueKeys`, `allNonEmpty`, `lookupKey`), refined wrappers, and proofs (`noPrefixImpliesUnique`, `lookupSwap`).
- `src/LH/ExamplesPositive.hs`: positive specs for RISC-IV mnemonics/registers and Wasm32 prefix pairs.
- `negative-tests/`: invalid cases expected to fail with `LIQUID: UNSAFE` (`NegDuplicateStr`, `NegEmptyKey`, `NegPrefixShadowCodes`, `NegRiscRegOrder`, `NegWasmOrder`), plus `NegStringPrefixLimitation` showing that PLE does not unfold `unpackCString#` for raw `String` prefix checks.
