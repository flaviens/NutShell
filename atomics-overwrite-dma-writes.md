# LR/SC and AMOs can overwrite DMA writes to the same word

(this report contains AI-generated text/code)

**Symptom.** Atomic instructions can silently overwrite data that devices write through the DMA port. For example, SCs can succeed although a device has written the same word since the LR. They then replace the new data with values computed from the old data. The program below lets `AXI4DMA` write to the word in which the core sets one bit. In your simulator, 11 of 256 device writes are lost with LR/SC and 11 with AMOs. With byte stores to the same word, all device writes are preserved.

**Cause.** `dmemXbar` serves DMA requests between any two accesses of the core. Therefore, DMA writes can come between the load and the store of LR/SC pairs and AMOs.

The reservation survives these writes because only SCs and trap returns clear it. The RISC-V manual forbids this: "The SC must fail if a write from some other device to the bytes accessed by the LR can be observed to occur between the LR and SC." For aligned AMOs, the manual specifies "a single memory operation that is both a load operation and a store operation simultaneously".

**Possible fix.** We put a fix on [a branch of our fork](https://github.com/OSCPU/NutShell/compare/master...flaviens:NutShell:dma-port-atomics). DMA writes to the cache line of the LR now clear the reservation. `CSR.scala` holds the virtual address of the LR. We therefore only compare the address bits within the page. SCs can now also fail after DMA writes to other addresses. The manual allows this because reservation sets can be "arbitrarily large".

DMA requests now wait while the core executes atomic instructions. They do not wait between an LR and its SC. Write bursts continue once they have begun because `dmemXbar` stays locked on them. SCs still fail after other SCs (#125).

**Test.** The program prints how many of 256 device writes were lost:

| The core sets the bit with | master | with the fix |
| --- | --- | --- |
| LR/SC | 11 | 0 |
| AMO | 11 | 0 |
| byte store | 0 | 0 |

We also ran 20,480 rounds with `AXI4DMA` modified to write faster, partly with Sv39. With the fix, all device writes were preserved. In our tests with cached data, the longest wait of single device writes grew from 12 to 16 cycles.

LR/SC loops now keep failing while DMA writes to the same line arrive without pause. The manual only guarantees progress if "no other harts or devices in the execution environment execute an unconditional store or AMO to that reservation set".

With the fix, `microbench.bin` still passes with `--diff` in the same number of cycles. We tested the in-order core in simulation. `CORE=ooo` does not elaborate at this commit, with or without the fix. We did not test the fix on FPGAs.

```
clang --target=riscv64 -march=rv64ima_zicsr -mabi=lp64 -mno-relax -nostdlib -static -fuse-ld=lld -Wl,-Ttext=0x80000000 dma_atomics.S -o dma_atomics.elf
llvm-objcopy -O binary dma_atomics.elf dma_atomics.bin
make emu
./build/emu -b 0 -e 0 -i dma_atomics.bin --no-diff
```

<details><summary>dma_atomics.S</summary>

```asm
// Does a write of a device survive an atomic instruction of the core on the same word?
// The device is AXI4DMA of the simulator. It copies 1 to 4 words, the last one is 0x100 and goes to `word`.
// 0 to 63 nops after its start the core sets bit 0 of `word`: with LR/SC, with an AMO, with a byte store.
#define DMA  0x40003000           // +0 destination, +4 source, +8 length: a write starts the copy, 0 = finished
#define UART 0x40600004

.macro lrsc
  lr.w t2, (s0)
  ori  t2, t2, 1
  sc.w a0, t2, (s0)
.endm
.macro amo
  amoor.w t2, t1, (s0)
.endm
.macro byte
  sb   t1, 0(s0)
.endm

// 256 rounds. s3 = rounds in which the access succeeded and 0x100 is missing after the end of the copy
.macro test access, text
  li   s3, 0
  li   s4, 0
1:sw   zero, 0(s0)
  li   a0, 0                      // result of the SC
  li   t1, 1
  srli t0, s4, 6
  slli t0, t0, 2
  sub  t2, s0, t0
  sw   t2, 0(s2)
  sub  t2, s1, t0
  sw   t2, 4(s2)
  andi t2, s4, 63
  slli t2, t2, 2
  la   t3, 2f
  add  t3, t3, t2
  addi t0, t0, 4
  fence
  sw   t0, 8(s2)
  jr   t3
2:.rept 64
  nop
  .endr
  \access
3:lw   t0, 8(s2)
  bnez t0, 3b
  fence
  lw   t0, 0(s0)
  andi t0, t0, 0x100
  or   t0, t0, a0
  seqz t0, t0
  add  s3, s3, t0
  addi s4, s4, 1
  li   t0, 256
  bltu s4, t0, 1b
  add  s5, s5, s3
  la   a1, \text
  call print
.endm

.globl _start
_start:
  la   s0, word
  la   s1, source
  li   s2, DMA
  li   s5, 0
  test lrsc, t_lrsc
  test amo,  t_amo
  test byte, t_byte
  snez a0, s5
  .word 0x0005006b                // GOOD TRAP if nothing was lost

print:                            // the text at a1, then s3 as three digits
  li   t2, UART
1:lbu  t0, 0(a1)
  beqz t0, 2f
  sb   t0, 0(t2)
  addi a1, a1, 1
  j    1b
2:li   t1, 100
3:divu t0, s3, t1
  remu s3, s3, t1
  addi t0, t0, '0'
  sb   t0, 0(t2)
  li   t3, 10
  divu t1, t1, t3
  bnez t1, 3b
  li   t0, '\n'
  sb   t0, 0(t2)
  ret

t_lrsc: .asciz "LR/SC: lost device writes "
t_amo:  .asciz "AMO:   lost device writes "
t_byte: .asciz "SB:    lost device writes "

  .balign 64
  .zero 48
word:   .word 0
  .balign 64
  .zero 48
source: .word 0x100
  .balign 64
```

</details>
