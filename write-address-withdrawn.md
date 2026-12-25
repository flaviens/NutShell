# NutShell hangs if the memory accepts the write data before the address

(this report contains AI-generated text/code)

**Symptom.** NutShell hangs if the memory accepts the last data beat before the write address. NutShell then drops `AWVALID` before the handshake. The memory therefore never receives the address. The cache keeps waiting for the write response. This hang requires external AXI slaves because slaves inside NutShell never accept the last data beat before the address.

AXI allows slaves to accept the data first: "The slave can assert WREADY before AWVALID or WVALID, or both, are asserted" (IHI 0022H, section A3.3.1). In contrast, masters must hold the address: "When asserted, AWVALID must remain asserted until the rising clock edge after the slave asserts AWREADY" (section A3.2.2).

**Cause.** `SimpleBus2AXI4Converter` derives `AWVALID` from the pending SimpleBus request. It completes this request once the last data beat is accepted, even if the address is still waiting. `AWVALID` then drops together with the request.

**Possible fix.** We put a fix on [a branch of our fork](https://github.com/OSCPU/NutShell/compare/master...flaviens:NutShell:aw-valid-until-handshake). The last beat now completes the request once both the address and the data have been accepted.

**Test.** `data_first.patch` (at the end of this description) makes the simulation memory accept the write data before the address. With this memory, the unmodified core hangs early in the Linux boot. The emulator then aborts because no instruction commits for 1,000 cycles. If we disable this check with `--no-diff`, the core commits no further instruction within 30 million cycles. With the fix, the boot continues with the same console output as with the original memory. We simulated 30 million cycles with these commands:

```
git apply data_first.patch
make emu
./build/emu -b 0 -e 0 -i ready-to-run/linux.bin -C 30000000 --diff ready-to-run/riscv64-nemu-interpreter-so
```

With the original memory, the fix does not change the number of instructions that `linux.bin` executes in these 30 million cycles. We also tested the modified converter alone. It completed all writes correctly when we delayed the address and data channels at random. We did not test the fix on an FPGA.

<details><summary>data_first.patch</summary>

```diff
--- a/src/main/scala/sim/NutShellSim.scala
+++ b/src/main/scala/sim/NutShellSim.scala
@@ -18,6 +18,7 @@
 
 import bus.axi4._
 import chisel3._
+import chisel3.util._
 import device.AXI4RAM
 import difftest._
 import difftest.fpga.DifftestMemCtrl
@@ -37,6 +38,14 @@
 
   memdelay.io.in <> soc.io.mem
   mem.io.in <> memdelay.io.out
+  // Take the write data first and the address after the last beat. AXI allows slaves to do this.
+  val data = Queue(memdelay.io.out.w, 8)
+  val complete = RegInit(false.B)
+  when (memdelay.io.out.w.fire && memdelay.io.out.w.bits.last) { complete := true.B }
+  when (memdelay.io.out.aw.fire) { complete := false.B }
+  mem.io.in.w <> data
+  mem.io.in.aw.valid := memdelay.io.out.aw.valid && complete
+  memdelay.io.out.aw.ready := mem.io.in.aw.ready && complete
 
   mmio.io.rw <> soc.io.mmio
 
```

</details>
