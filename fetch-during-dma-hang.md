# NutShell can hang if instruction fetches meet DMA writes

(this report contains AI-generated text/code)

**Symptom.** NutShell can hang if the core fetches new instructions during DMA writes. For example, our build of your test `src/test/testcase/tests/dma.c` hangs in your simulator right after it has started `AXI4DMA`. The program below reproduces the hang with `nop`s.

**Cause.** Stage 3 of the cache only accepts requests while the previous requester is ready for responses, even if the stage is empty. If this requester was the DMA port, its ready signal follows `BREADY` during DMA writes. `AXI4DMA` raises `BREADY` only after its write data have been accepted.

Instruction cache misses probe the data cache. The core hangs if the probe arrives between the write address and the write data. The probe then waits in stage 2 for `BREADY`, while the write data wait behind the probe.

AXI forbids this dependency: "The slave must not wait for the master to assert BREADY before asserting BVALID" (IHI 0022H, section A3.3.1). Masters may also wait for `BVALID` before they raise `BREADY`. In our test, such masters hang with their first write, even without instruction cache misses.

**Possible fix.** We put a fix on [a branch of our fork](https://github.com/OSCPU/NutShell/compare/master...flaviens:NutShell:cache-stage3-ready). Stage 3 now also accepts requests while it is empty. This cannot overwrite or reorder requests. The line comes from your commit 70573895fe, which is on `dev-tlb` but not in master. The combinational loop described in #95 stays as it is.

**Test.** The program copies 1 KB with `AXI4DMA` while the core runs 2,048 `nop`s. We also ran your `dma.c` with our own versions of the runtime functions.

| Program | master | with the fix |
| --- | --- | --- |
| `nop`s not in the instruction cache yet | hangs after 26 instructions | passes in 6,879 cycles |
| `nop`s already in the instruction cache (`-DWARM`) | passes in 10,030 cycles | passes in 9,538 cycles |
| your `dma.c` | hangs after 131,421 instructions | passes in 1,155,134 cycles |

We then delayed the fetch by 0 to 63 cycles, which covers several DMA reads and writes. On master, 16 of these 64 runs hang. With the fix, all of them pass.

With the fix, `microbench.bin` still passes with `--diff` in the same number of cycles. We only tested the in-order core in simulation. We do not know whether the hang can occur on your FPGA boards because the Xilinx IP that drives the DMA port there is not part of this repository.

```
clang --target=riscv64 -march=rv64ima_zicsr -mabi=lp64 -mno-relax -nostdlib -static -fuse-ld=lld -Wl,-Ttext=0x80000000 dma_fetch.S -o dma_fetch.elf
llvm-objcopy -O binary dma_fetch.elf dma_fetch.bin
make emu
./build/emu -b 0 -e 0 -C 1000000 -i dma_fetch.bin --no-diff
```

<details><summary>dma_fetch.S</summary>

```asm
// Can the core fetch new instructions while a device writes to memory?
// The device is AXI4DMA of the simulator, it copies 256 words. Meanwhile, the core runs 2,048 nops that are not in the instruction cache yet.
// With -DWARM, the core has already run the same nops once before the device starts. Nothing else differs.
#define DMA  0x40003000           // +0 destination, +4 source, +8 length: a write starts the copy, 0 = finished
  .globl _start
_start:
  la   s0, target
  la   s1, source
  li   s2, DMA
  sw   s0, 0(s2)
  sw   s1, 4(s2)
#ifdef WARM
  li   s3, 0
#else
  li   s3, 1                      // straight to the second pass
#endif
again:
  slli t0, s3, 10                 // first pass: length 0, the device stays off. Second pass: 1,024 bytes
  j    1f
  .balign 64
1:fence
  sw   t0, 8(s2)
  .rept 16 * 128
  nop
  .endr
  addi s3, s3, 1
  li   t0, 2
  bltu s3, t0, again
2:lw   t0, 8(s2)                  // until the device has finished
  bnez t0, 2b
  fence
  lw   a0, 1020(s0)               // the last word must be there
  addi a0, a0, -0x55
  .word 0x0005006b                // GOOD TRAP if a0 = 0
3:j    3b
  .balign 64
target: .zero 1024
source: .zero 1020
  .word 0x55
```

</details>
