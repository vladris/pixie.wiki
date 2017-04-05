Dedust is a disassembler which converts a Pixie program back to its textual representation.

# Usage

Disassembler script is `/dust/dedust.py`. Usage: `dedust <program>`

# Output

Output consists of several columns: `<offset>: <op code> <operand1> <operand2> | <raw data>`. For example, this is a disassembly of the countdown program:

```
0x0000: mov     r0 0x000a | 00007 00010
0x0002: out 0x0000     r0 | 03952 00000
0x0004: sub     r0 0x0001 | 00519 00001
0x0006: jnz     r0 0x0002 | 03335 00002
0x0008: jnz 0x0001 0xffff | 03447 00001 65535
```

Instructions have variable size, so instruction at offset `0x0008` is decoded from 3 raw words, while the others are decoded from 2 raw words.

# Note

Pixie programs consist of both code and data with no way to disambiguate between them. Dedust attempts to decode everything as instructions and marks data as such only when it cannot be properly decoded into an instruction. This means there are values which can be misinterpreted as code.