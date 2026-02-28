# Byte Offset Output in wasm2wat

## Problem

`wasm2wat` produces WAT text output from a WASM binary, but does not include the byte offsets of instructions from the original binary. This information is needed by tools like [watnot](https://github.com/spratt/watnot) that correlate WAT output with source maps to inject source code comments.

## Key Insight

**Byte offsets are tracked in the IR.** When `ReadBinaryIr()` parses a WASM binary, every `Expr` node gets a `Location` with `loc.offset` set to the byte position of the opcode in the binary stream. This offset is preserved through to the WAT writer.

**Bug fix:** The original `loc.offset` pointed *past* the instruction (after immediates were read), not at the opcode byte. This was because `AppendExpr()` called `GetLocation()` which read `state->offset` after the opcode and all immediates had been consumed. We fixed this by capturing the offset in `OnOpcode()` (before immediates are read) and storing it in a new `opcode_offset_` member of `BinaryReaderIR`.

## Architecture Overview

```
WASM binary
    │
    ▼
ReadBinaryIr()              ← sets expr->loc.offset for every instruction
    │                          (fixed to point at opcode byte, not past immediates)
    ▼
Module IR (each Expr has loc.offset)
    │
    ▼
WriteWat() → WatWriter
    ├─ Unfolded: WriteExprList() → ExprVisitor → ExprVisitorDelegate::OnXxxExpr()
    └─ Folded:   WriteFoldedExprList() → PushExpr() → FlushExprTree()
    │
    ▼
WAT text output + JSON offset map (via --offset-map)
```

## Relevant Files

| File | Role |
|------|------|
| `src/tools/wasm2wat.cc` | CLI entry point, option parsing |
| `include/wabt/wat-writer.h` | `WriteWatOptions` struct, `WriteWat()` declaration |
| `src/wat-writer.cc` | WAT text emitter |
| `include/wabt/common.h:205-235` | `Location` struct with `offset` field |
| `src/binary-reader-ir.cc` | `BinaryReaderIR` — populates `expr->loc.offset` |
| `include/wabt/ir.h` | IR data structures — `Expr` base class has `Location loc` |

## Implementation: `--offset-map` (Approach B)

The `--offset-map` flag writes a JSON file mapping WAT output line numbers to WASM byte offsets.

### Example

```sh
wasm2wat input.wasm -o output.wat --offset-map output.offsets.json
```

WAT file (unchanged):
```wat
(module
  (type (;0;) (func (param i32 i32) (result i32)))
  (func (;0;) (type 0) (param i32 i32) (result i32)
    local.get 0
    local.get 1
    i32.add)
  (export "add" (func 0)))
```

Offset map file:
```json
{
  "version": 1,
  "mappings": [
    { "watLine": 4, "offset": 35 },
    { "watLine": 5, "offset": 37 },
    { "watLine": 6, "offset": 39 }
  ]
}
```

Works with `--fold-exprs` too — the line numbers and offsets adjust accordingly.

### Changes Made

**1. Fix `loc.offset` to point at the opcode byte** (`src/binary-reader-ir.cc`):

Added an `opcode_offset_` member to `BinaryReaderIR`. Set it in `OnOpcode()` using `state->offset - opcode.GetLength()` (accounts for multi-byte prefix opcodes). Modified `AppendExpr()` to use `opcode_offset_` instead of `state->offset`.

**2. Add `offset_map_stream` to `WriteWatOptions`** (`include/wabt/wat-writer.h`):

```cpp
struct WriteWatOptions {
  // ... existing fields ...
  Stream* offset_map_stream = nullptr;  // If non-null, write JSON offset map.
};
```

**3. Track line numbers and record offsets** (`src/wat-writer.cc`):

Added members to `WatWriter`:
```cpp
int current_line_ = 1;
std::vector<std::pair<int, size_t>> offset_map_;
```

Increment `current_line_` in `WriteNextChar()` when a newline is emitted.

`RecordOffset()` accounts for the pending newline that hasn't been flushed yet — if `next_char_` is `Newline` or `ForceNewline`, the instruction will appear on `current_line_ + 1`.

`WriteOffsetMap()` writes the accumulated mappings as JSON to `offset_map_stream` after `WriteModule()` completes.

**Unfolded path**: Added `writer_->RecordOffset(expr)` as the first line of every `OnXxxExpr()` and `BeginXxxExpr()` delegate method. Structural callbacks (`EndBlockExpr`, `EndIfExpr`, `AfterIfTrueExpr`, etc.) are skipped since they don't represent opcodes.

**Folded path**: Added `RecordOffset(expr_tree.expr)` at the top of each special case in `FlushExprTree()` (Block, Loop, If, Try, TryTable). The default case goes through `WriteExpr()` which uses the delegate methods that already call `RecordOffset`.

**4. Add CLI option** (`src/tools/wasm2wat.cc`):

```cpp
parser.AddOption(
    '\0', "offset-map", "FILENAME",
    "Write a JSON file mapping WAT line numbers to WASM byte offsets",
    [](const char* argument) { ... });
```

Creates a `FileStream` for the offset map file and assigns it to `wat_options.offset_map_stream`.

## Not Implemented: Inline WAT Comments (Approach A)

An alternative approach would add a `--offset-comments` flag that appends `;;` comments with hex byte offsets to each instruction line:

```wat
(func $add (param $a i32) (param $b i32) (result i32)
  local.get $a  ;; @0x23
  local.get $b  ;; @0x25
  i32.add       ;; @0x27
)
```

This is useful for human reading but not needed by watnot, which uses the JSON offset map programmatically. Could be added later if desired.
