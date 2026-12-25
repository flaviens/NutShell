# AMOs read devices before they raise store page faults

(this report contains AI-generated text/code)

**Symptom.** Pending interrupts can disappear if AMOs to devices raise store page faults, because the in-order core reads the device before it raises the fault. For example, AMOs to the claim register of the PLIC claim the pending interrupt even if the page is read-only or its dirty bit is clear. Cached memory hides the problem because the additional read has no visible effect there.

**Cause.** `UnpipelinedLSU.scala` splits AMOs into a load (`s_amo_l`) and a store (`s_amo_s`). For the load, `EmbeddedTLB.scala` only checks the read permission. The TLB notices the missing write permission when the store arrives. At this point, the load has already reached the device.

According to the section "Idempotency PMAs" of the privileged specification, "speculative or redundant accesses must be avoided" if accesses are non-idempotent.

**Possible fix.** We put a fix on [a branch of our fork](https://github.com/OSCPU/NutShell/compare/master...flaviens:NutShell:amo-write-permission). The TLB already receives `ISAMO` to choose between load and store page faults. With the fix, it uses the same signal to check the write permission and the dirty bit before the load. The out-of-order core already checks AMOs as writes (`pfType` in `LSU.scala`).

The fix keeps AMOs to devices working. If device regions are not meant to support AMOs, these AMOs would have to raise access faults, again without reading the device.

**Test.** In the program below, an AMO to the claim register raises a store page fault while interrupt 1 is pending. The program then checks that the interrupt can still be claimed. We ran four variants in your simulator:

| Access | Page | Options | master | with the fix |
| --- | --- | --- | --- | --- |
| AMO | dirty bit clear | | `HIT BAD TRAP` | `HIT GOOD TRAP` |
| AMO | read-only | `-DREADONLY` | `HIT BAD TRAP` | `HIT GOOD TRAP` |
| store | dirty bit clear | `-DSTORE` | `HIT GOOD TRAP` | `HIT GOOD TRAP` |
| store | read-only | `-DSTORE -DREADONLY` | `HIT GOOD TRAP` | `HIT GOOD TRAP` |

With the fix, `microbench.bin` still passes with `--diff` in the same number of cycles.

```
clang --target=riscv64 -march=rv64ima_zicsr_zifencei -mabi=lp64 -mno-relax -nostdlib -static -fuse-ld=lld -Wl,-Ttext=0x80000000 amo_fault_claim.S -o amo_fault_claim.elf
llvm-objcopy -O binary amo_fault_claim.elf amo_fault_claim.bin
make emu
./build/emu -b 0 -e 0 -i amo_fault_claim.bin --no-diff
```

<details><summary>amo_fault_claim.S</summary>

```asm
# AMOs that raise store page faults must not access memory. Here, the AMO points to the claim register of the PLIC.
# Reading this register claims the pending interrupt. The page is readable, but its dirty bit is clear.
# After the fault, interrupt 1 must still be claimable. The program ends with GOOD TRAP in this case.
# Otherwise, a0 is 1 (the interrupt is gone), 2 (wrong trap) or 3 (the interrupt never became pending).
# -DREADONLY: the write permission is missing. -DSTORE: a store replaces the AMO.

#define PIN  0x40004000             /* AXI4MeipGen of the simulated SoC: bit 0 drives interrupt 1 */
#define PLIC 0x3c000000
#ifdef READONLY
#define FLAGS 0x43                  /* V R A */
#else
#define FLAGS 0x47                  /* V R W A */
#endif

  .option norvc
  .globl _start
_start:
  la    t0, trap
  csrw  mtvec, t0
  csrw  mie, x0
  li    s0, PLIC
  li    s1, PLIC + 0x200000
  li    t0, 1
  sw    t0, 4(s0)                   # priority of interrupt 1
  sw    x0, 0(s1)                   # threshold
  li    t1, PLIC + 0x2000
  li    t0, 2
  sw    t0, 0(t1)                   # enable interrupt 1
  li    t1, PIN
  li    t0, 1
  sw    t0, 0(t1)                   # raise the line ...
  li    t2, 1000
1:
  li    t1, PLIC + 0x1000
  lw    t0, 0(t1)
  andi  t0, t0, 2
  bnez  t0, 2f                      # ... until interrupt 1 is pending
  addi  t2, t2, -1
  bnez  t2, 1b
  li    a0, 3
  j     done
2:
  li    t1, PIN
  sw    x0, 0(t1)                   # lower the line, the interrupt stays pending
  lw    x0, 0(t1)
  la    t0, table
  srli  t0, t0, 12
  li    t1, 8 << 60
  or    t0, t0, t1
  csrw  satp, t0
  sfence.vma
  li    t0, 0x1800
  csrc  mstatus, t0
  li    t0, 0x0800
  csrs  mstatus, t0
  la    t0, smode
  csrw  mepc, t0
  mret

  .balign 4
smode:
  addi  a1, s1, 4                   # claim register
  li    a2, 0
insn:
#ifdef STORE
  sw    x0, 0(a1)
#else
  amoadd.w a2, x0, (a1)             # raises the store page fault
#endif
  li    a0, 2
  ecall

  .balign 4
trap:
  csrr  t0, mcause
  li    t1, 15
  li    a0, 2
  bne   t0, t1, done
  csrr  t0, mepc
  la    t1, insn
  bne   t0, t1, done
  lw    a3, 4(s1)                   # claim: must return interrupt 1
  li    t1, 1
  li    a0, 0
  beq   a3, t1, done
  li    a0, 1
done:
  .word 0x0005006b                  # nut_trap: GOOD TRAP if a0 = 0
9:
  j     9b

  .balign 4096
table:
  .dword ((low - _start + 0x80000000) >> 12 << 10) | 1
  .dword 0
  .dword (0x80000000 >> 12 << 10) | 0xcf
  .balign 4096
low:                                # 2 MiB pages of the first GiB
  .org  low + ((PLIC + 0x200000) >> 21) * 8
  .dword ((PLIC + 0x200000) >> 12 << 10) | FLAGS
  .balign 4096
```

</details>
