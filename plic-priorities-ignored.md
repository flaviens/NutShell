# PLIC ignores interrupt priorities and thresholds

(this report contains AI-generated text/code)

**Symptom.** Drivers can claim masked interrupts again and again because the PLIC ignores priority 0. For example, Linux writes priority 0 to mask `IRQF_ONESHOT` interrupts until their threaded handlers have run. It then completes the interrupt and claims until the claim register returns 0. This PLIC keeps returning the masked interrupt while the device raises it. The handler in the program below masks, completes and claims in the same order. In your simulator, it claims the interrupt 3,998 times in 100,000 cycles. Only the first claim is correct.

We read this in the sources of Linux v6.0 but did not run it. In v5.19, `irq-sifive-plic.c` also clears the enable bit, which hides the problem.

**Cause.** `AXI4PLIC.scala` stores the priorities and thresholds without using them. The claim register holds the lowest ID among the pending and enabled interrupts. `meip` is high whenever this ID is not 0.

The PLIC specification reserves priority 0 for "never interrupt". It also requires the PLIC to mask interrupts "of a priority less than or equal to `threshold`". Claims must return the ID of the "highest priority pending interrupt". Hardwired priorities would be legal, but all 32 bits of these registers are writable.

**Possible fix.** We put a fix on [a branch of our fork](https://github.com/OSCPU/NutShell/compare/master...flaviens:NutShell:plic-priority-threshold). The claim register now selects the interrupt with the highest priority. The lowest ID wins if priorities are equal. `meip` is high if the selected priority exceeds the threshold.

Priorities and thresholds now also reset to 0. Interrupts therefore stay masked until software writes their priorities. Your boot loader (`plic_init` in riscv-pk) and the PLIC driver in your Linux 4.18 already do this. We found no PLIC accesses in nexus-am.

**Test.** The program keeps interrupt 1 high and prints these values:

| Step | Priority | Threshold | Value | Specification | master | with the fix |
| --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 0 | `mip.MEIP` | 1 | 1 | 1 |
| B | 1 | 1 | `mip.MEIP` | 0 | 1 | 0 |
| C | 0 | 0 | `mip.MEIP` | 0 | 1 | 0 |
| D | 0 | 0 | claimed ID | 0 | 1 | 0 |
| E | 0 after the first claim | 0 | claims in 100,000 cycles | 1 | 3,998 | 1 |

With the fix, `microbench.bin` still passes with `--diff` in the same number of cycles. We did not test the fix on an FPGA.

The simulated SoC only has one interrupt, but the FPGA configurations have 2 to 5. We therefore also tested the PLIC alone with 5 interrupts. On master, the claim register returned interrupt 2 (priority 2) while interrupt 5 (priority 6) was pending. With the fix, the PLIC follows our model of the specification under random accesses. The only exceptions concern existing behavior that the fix does not change, such as accepting completions of disabled interrupts.

```
clang --target=riscv64 -march=rv64ima_zicsr -mabi=lp64 -mno-relax -nostdlib -static -fuse-ld=lld -Wl,-Ttext=0x80000000 plic_priority.S -o plic_priority.elf
llvm-objcopy -O binary plic_priority.elf plic_priority.bin
make emu
./build/emu -b 0 -e 0 -i plic_priority.bin --no-diff
```

<details><summary>plic_priority.S</summary>

```asm
# Interrupts with priority 0 must never interrupt. The PLIC must also mask interrupts whose priority does not exceed the threshold.
# Interrupt 1 stays high from step A to the end. The program prints the values that it reads. The value required by the PLIC specification follows in brackets.
# In step E, the handler masks the interrupt as Linux v6.0 does: it writes priority 0 (plic_irq_mask), completes the interrupt (plic_irq_eoi)
# and claims until the claim register returns 0 (plic_handle_irq). The program ends with GOOD TRAP if all values are as required.

#define PIN    0x40004000            /* AXI4MeipGen of the simulated SoC: bit 0 drives interrupt 1 */
#define PLIC   0x3c000000
#define UART   0x40600004
#define WINDOW 100000                /* cycles of step E */

  .option norvc
  .macro print_value name, reg, want  # "name value (want)"
  la    a0, \name
  mv    a1, \reg
  li    a2, \want
  jal   print
  .endm

  .globl _start
_start:
  la    sp, stack
  la    t0, trap
  csrw  mtvec, t0
  csrw  mie, x0
  li    s0, PLIC                    # priority of interrupt 1: s0 + 4
  li    s1, PLIC + 0x200000         # threshold: s1, claim and complete: s1 + 4
  li    s2, 0                       # number of wrong values
  li    s3, 0                       # number of claims in step E
  li    t0, 1
  sw    t0, 4(s0)                   # priority 1
  sw    x0, 0(s1)                   # threshold 0
  li    t1, PLIC + 0x2000
  li    t0, 2
  sw    t0, 0(t1)                   # enable interrupt 1
  li    t1, PIN
  li    t0, 1
  sw    t0, 0(t1)                   # raise the line

  jal   meip                        # A: priority 1, threshold 0
  print_value A, a3, 1

  li    t0, 1
  sw    t0, 0(s1)
  jal   meip                        # B: priority 1, threshold 1
  print_value B, a3, 0

  sw    x0, 0(s1)
  sw    x0, 4(s0)
  jal   meip                        # C: priority 0, threshold 0
  print_value C, a3, 0

  lw    s4, 4(s1)                   # D: claim with priority 0
  sw    s4, 4(s1)
  print_value D, s4, 0

  li    t0, 1
  sw    t0, 4(s0)                   # E: priority 1 again, take the interrupt
  csrr  s5, mcycle
  li    t0, WINDOW
  add   s5, s5, t0                  # end of the window
  li    t0, 0x800
  csrw  mie, t0
  csrsi mstatus, 8
1:
  csrr  t0, mcycle
  bltu  t0, s5, 1b
  csrci mstatus, 8
  print_value E, s3, 1

  snez  a0, s2
  .word 0x0005006b                  # nut_trap: GOOD TRAP if a0 = 0
2:
  j     2b

  .balign 4
trap:                               # machine external interrupt
  addi  sp, sp, -16
  sd    t0, 0(sp)
  sd    t1, 8(sp)
3:
  lw    t0, 4(s1)                   # claim
  beqz  t0, 4f
  addi  s3, s3, 1
  sw    x0, 4(s0)                   # mask: priority 0
  sw    t0, 4(s1)                   # complete, the line is still high
  csrr  t1, mcycle
  bltu  t1, s5, 3b                  # claim again
  csrw  mie, x0                     # end of the window
4:
  ld    t0, 0(sp)
  ld    t1, 8(sp)
  addi  sp, sp, 16
  mret

meip:                               # a3 = mip.MEIP, some time after the last write
  lw    x0, 0(s1)
  li    t0, 200
5:
  addi  t0, t0, -1
  bnez  t0, 5b
  csrr  a3, mip
  srli  a3, a3, 11
  andi  a3, a3, 1
  ret

print:                              # a0 text, a1 value, a2 required value (one digit)
  beq   a1, a2, 6f
  addi  s2, s2, 1
6:
  li    t1, UART
7:
  lbu   t0, 0(a0)
  beqz  t0, 8f
  sw    t0, 0(t1)
  addi  a0, a0, 1
  j     7b
8:
  mv    t3, sp                      # decimal digits, last one first
  li    t2, 10
9:
  remu  t0, a1, t2
  divu  a1, a1, t2
  addi  t3, t3, -1
  addi  t0, t0, 48
  sb    t0, 0(t3)
  bnez  a1, 9b
10:
  lbu   t0, 0(t3)
  sw    t0, 0(t1)
  addi  t3, t3, 1
  bne   t3, sp, 10b
  li    t0, 32
  sw    t0, 0(t1)
  li    t0, 40
  sw    t0, 0(t1)
  addi  t0, a2, 48
  sw    t0, 0(t1)
  li    t0, 41
  sw    t0, 0(t1)
  li    t0, 10
  sw    t0, 0(t1)
  ret

A: .asciz "A priority 1, threshold 0, MEIP: "
B: .asciz "B priority 1, threshold 1, MEIP: "
C: .asciz "C priority 0, threshold 0, MEIP: "
D: .asciz "D priority 0, claimed interrupt: "
E: .asciz "E priority 0 after the first claim, claims in 100000 cycles: "
  .balign 16
  .space 256
stack:
```

</details>
