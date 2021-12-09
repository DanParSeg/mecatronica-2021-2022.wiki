```
Overall specs:
12MHz clock
1 stage instructions: (fetch, decode, execute, write in a single clock pulse)
8 bit instructions: 4bit opcode 4bit args
15 unique instructions

Registers:
4 general purpose registers (r0, r1, r2, r3)
r1 can be a pointer
r1, r2 are usually args of the operations
r0 is usually the result

ALU and control:
tipo r0=r1xr2  add sub and nand    argumentos:           reads: r1,r2     writes: r0
tipo r0=xr0    left right addi     argumentos: r0        reads: r0        writes: r0

tipo rn=rm     copy                argumentos: rn rm     reads: rn        writes: rm
tipo rn=0      zero                argumentos: rn        reads:           writes: rn
tipo addr      st                  argumentos: r1,r2     reads: r1        writes: r0
tipo addr      ld                  argumentos: r1        reads: r1        writes: r0
tipo flags     frst cmp            argumentos: r1,r2     reads: r0        writes: r0
tipo especial  io jump             argumentos: r1,r2     reads: r0        writes: r0

Flags:
TODO: poner flags

IO ports:
1 byte input 1 byte output
ports can be accessed using a special instruction

Program counter:
TODO: explicar

RAM:
256 bytes data, 256 bytes program

Possible upgrades:
cache, stack, load ram from external drive, upgrade immediate load, instruction set

external assembler:
generates hex data that can be pasted directly into program and data memories

programs:
9-7
bubblesort
fibonacci
siguelineas
```