# Synopsis

WASM is relatively new to V8 and is very actively evolving, so it acts as an interesting attack vector with [no CVEs ever](https://www.cve.org/CVERecord/SearchResults?query=WASM).

Fuzzilli is built around JavaScript, but we want to adapt it to support this new surface area.

We'd probably be focusing around the places where JavaScript and WASM interoperate, as that seems to be where the most interesting CVEs/bugs are (says who??).  

# Progress

None so far.

# Prior/External Work

## [(Built-in) Fuzzili Wasm](https://github.com/googleprojectzero/fuzzilli/issues/481#issuecomment-2634336375)

They just (Febuary) merged some preliminary WASM support, but there's still some missing stuff 

## [Fuzzilli4Wasm](https://github.com/P1umer/fuzzilli4wasm)

3 years old, unsure of how far they got in it, but apparently it can run.

(e.g. https://github.com/googleprojectzero/fuzzilli/issues/525)

## [V8 WASM "Fuzzing"](https://github.com/v8/v8/blob/2688f280b4ed38f65993d88aecae217d3be8245b/src/runtime/runtime-test-wasm.cc#L1042)

There's existing functionality in `GenerateRandomWasmModule` to generate random modules and seeing what happens.