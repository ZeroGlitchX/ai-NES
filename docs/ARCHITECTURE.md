# ai-NES Architecture

The CPU advances the PPU and cartridge mapper on each timed bus access. The PPU supplies the addresses it fetches, and each mapper decides how its board responds. The APU uses the elapsed CPU cycles to generate sound for the browser's AudioWorklet. Follow a CPU write through to the displayed pixel in the [graphics pipeline diagram](../ai-nes-graphics-pipeline.svg).

## 1. PPU and mapper interface

### Capability-driven mapper system

The CPU and PPU are mapper-agnostic. The factory resolves the cartridge's mapper and submapper when the ROM loads, and the cores then call methods on that instance. For example, mapper 47 inherits MMC3's A12 interrupt logic and overrides PRG and CHR page selection for its switchable block. The PPU uses the same fetch code for both boards. [Factory lookup](../src/mappers/mapper-factory.js#L97-L118) · [Mapper 47](../src/mappers/mapper047.js#L9-L32)

To add a board that uses existing bus events, implement its behavior in a mapper class and register the class with `registerMapper(mapperId, mapperClass, submapperId)`. The submapper argument is optional. For example, `registerMapper(4, Mapper006, 1)` selects the MMC6 class for mapper 4, submapper 1. [Mapper registration](../src/mappers/mapper-factory.js#L75-L86) · [Built-in boards](../src/mappers/mapper-factory.js#L120-L139)

An **address notification** lets a board observe the bus before the PPU reads or writes data. A **data access** asks the board for a byte or sends it a write. MMC2 opts into notifications to update its CHR latch and inherits the base CHR reader. MMC5 overrides the data access methods to interpret the sequence of reads. [MMC2 opt-in](../src/mappers/mapper009.js#L18-L20) · [Base CHR reader](../src/mappers/mapper-base.js#L1018-L1024) · [MMC5 read methods](../src/mappers/mapper005.js#L858-L871)

| Event | What the PPU does |
| --- | --- |
| Bus address | `setBusAddress()` masks the address to 14 bits, checks the A12 fallback, records the address, then calls `notifyVramAddressChange(addr, mapperContext)` if `hasVramAddressHook` is set and the method exists. Repeating the same address still sends a notification. |
| Pattern data, `$0000–$1FFF` | `readVram()` and `writeVram()` call `ppuRead(addr, fetchType, ctx)` and `ppuWrite(addr, value, fetchType, ctx)` when present. An unanswered pattern read returns zero. |
| Nametable data, `$2000–$3EFF` | The PPU calls `readNametable(addr, fetchType, ctx)` or `setNametableByte(addr, value, ctx)` when present. A null or undefined read, or an unhandled write, falls back to mirrored PPU memory. BaseMapper supplies both methods. |
| Palette data, `$3F00–$3FFF` | The PPU handles palette RAM. Pixel lookup goes directly to `readPaletteRam()`. |

The PPU labels background pattern reads `bg`, background nametable and attribute reads `tile` and `attribute`, sprite fetches `sprite`, and CPU-port accesses `cpu`. The mapper context (`ctx` above) is a reused object with the PPU clock, scanline, dot, scroll registers, control and mask state, bus address, and CIRAM page accessors. [Context](../src/ppu.js#L412-L429) · [Background fetches](../src/ppu.js#L954-L985) · [Sprite fetches](../src/ppu.js#L992-L1051)

`setBusAddress()` checks both the board's opt-in flag and the callback. Each call to `readVram()` sets the bus address before it asks for data. These excerpts show the two guards in the order a nametable read encounters them. [PPU bus dispatch](../src/ppu.js#L533-L572)

```javascript
// setBusAddress()
if (mapper && mapper.hasVramAddressHook && typeof mapper.notifyVramAddressChange === "function") {
  mapper.notifyVramAddressChange(busAddr, this.getMapperContext());
}

// readVram(), in the nametable address range
if (mapper && typeof mapper.readNametable === "function") {
  const value = mapper.readNametable(vramAddr, context, this.getMapperContext());
  if (value !== null && value !== undefined) {
    return value & 0xFF;
  }
}
return this.vramMem[this.mirrorAddress(vramAddr)] & 0xFF;
```

### How the boards use those paths

| Board | Trigger | Result |
| --- | --- | --- |
| MMC3, MMC6 and mapper 47 | The address hook observes A12 high after at least eight PPU clocks low while rendering is enabled. | Reloads or decrements the IRQ counter. The counter result, IRQ enable and revision determine whether it requests an interrupt. [Edge filter](../src/mappers/mapper004.js#L229-L253) · [IRQ counter](../src/mappers/mapper004.js#L337-L359) |
| MMC2 | Left latch matches exactly `$0FD8` or `$0FE8`. Right latch matches `$1FD8–$1FDF` or `$1FE8–$1FEF`. | The triggering fetch uses the previous CHR mapping. The next address notification applies the pending 4 KB pages before checking for another match. [MMC2 latch](../src/mappers/mapper009.js#L101-L121) |
| MMC4 | Left latch matches the full ranges `$0FD8–$0FDF` and `$0FE8–$0FEF`. The right ranges and deferred update match MMC2. | Different fine-Y rows can trigger the left latch on MMC4. [MMC4 latch](../src/mappers/mapper010.js#L43-L64) |
| MMC5 | Both `ppuRead()` and `readNametable()` feed `_mapperReadVram()`. It counts nametable tile reads and recognizes repeated nametable addresses. | Uses the read sequence to select CHR banks, track scanlines and compare the scanline IRQ target. Nametable mapping can select either CIRAM page, ExRAM or fill data. [Read routing](../src/mappers/mapper005.js#L858-L871) · [Scanline detection and fetch count](../src/mappers/mapper005.js#L495-L545) |

**MMC5 CHR selection.** Set A uses registers `$5120–$5127`. Set B uses `$5128–$512B`. With 8×8 sprites, `_updateChrBanks()` always selects A. With 8×16 sprites, tile counts 32–39 select A. At other counts, rendering in-frame selects B. Outside the frame, those other counts select A when the last recorded CHR register is at or below `$5127`, and B otherwise. Reset and 8×8 mode clear the recorded register to zero. Reads labeled `bg` and `sprite` use the same selected bank at a given tile count. [Bank selection](../src/mappers/mapper005.js#L319-L365)

### Mapper capability flags

| Field | How the implementation uses it |
| --- | --- |
| `hasVramAddressHook` | BaseMapper sets this from `enableVramAddressHook()`. MMC2, MMC4 and the MMC3 family opt into address notifications. |
| `hasScanlineIrq` | Enables the PPU's fallback A12 path when the address hook is disabled and `scanlineCounter(ctx)` exists. All built-in boards leave the fallback disabled. |
| `hasChrLatch` | Defaults to false. MMC2 and MMC4 implement latching in their address callbacks. |
| `hasNametableOverride` | Defaults to false. The debug nametable dump checks it. The renderer calls the nametable methods when present. |
| `hasPpuA13ChrSwitch` | Defaults to false. MMC5 selects its CHR set using the sprite-size, fetch-count and frame-state rules above. |
| `_hasCpuClockHook` | BaseMapper sets this from `enableCpuClockHook()`. Inside `cpuClock(cycles)` it gates one `processCpuClock()` call per elapsed cycle. MMC5 uses this for its PPU idle timer, and FME-7 uses it for its IRQ counter and sound chip. |

The three fields `hasChrLatch`, `hasNametableOverride` and `hasPpuA13ChrSwitch` are independent of PPU rendering dispatch. [Base flags](../src/mappers/mapper-base.js#L69-L96) · [CPU clock hook](../src/mappers/mapper-base.js#L214-L228) · [PPU fallback](../src/ppu.js#L500-L531) · [Debug nametable reads](../debug/debug.js#L179-L205)

### Other timing hooks

- The PPU forwards register writes that pass its warm-up check to `onPpuRegisterWrite(addr, value, ctx)`. MMC5 records the byte and reevaluates CHR banks on `$2000` writes. [Register writes](../src/ppu.js#L765-L780) · [MMC5 register tracking](../src/mappers/mapper005.js#L684-L692)
- The PPU calls `onStartScanline(scanline, renderingEnabled, ctx)` at dot 0 of each line. It calls `onEndScanline(scanline, ctx)` at dot 4 of visible and pre-render lines when rendering is enabled. MMC5 inherits the empty scanline hooks. Its IRQ comes from `_detectScanlineStart()` during reads. [Scanline hooks](../src/ppu.js#L1364-L1370) · [Start of line](../src/ppu.js#L1462-L1469)
- MMC5 refreshes an idle counter on PPU reads. Three mapper CPU clocks without a refresh clear its in-frame flag. Reads of the NMI vector at `$FFFA/$FFFB` go through its CPU register handler and clear in-frame and scanline IRQ state. [Idle counter](../src/mappers/mapper005.js#L694-L706) · [Vector reads](../src/mappers/mapper005.js#L842-L854)

## 2. CPU-Driven Timing Model

### The per-cycle pipeline

A single instruction can fetch its opcode, read operands and write a PPU or mapper register on different CPU cycles. Interleaving the PPU with those accesses lets a board observe which fetches occurred before a register write took effect. In `CPU.memoryWrite()`, the write falls between the two clock boundaries. [Timed write](../src/cpu.js#L373-L382)

```javascript
this._startCycle(false);
this._write(effectiveAddr, writeValue);
this._endCycle(false);
```

1. `_startCycle()` increments the CPU counters and calls `ppu.clockCpuCycle()`. The PPU advances three dots on NTSC and Dendy, or sixteen dots per five CPU cycles on PAL. [Region timing](../src/ppu.js#L277-L319)
2. The CPU calls the mapper's `step(1)` and `cpuClock(1)` methods when present. BaseMapper supplies an empty `step()` and checks its CPU-clock flag inside `cpuClock()` before invoking `processCpuClock()`.
3. The CPU performs the bus read or write. For a PPU register write, the PPU has already advanced for that bus cycle.
4. `_endCycle()` samples the NMI edge and IRQ level. [CPU bus cycles](../src/cpu.js#L275-L326) · [Timed accesses](../src/cpu.js#L361-L381) · [Mapper clocks](../src/mappers/mapper-base.js#L214-L228)

For example, an NTSC `STA $2005` using absolute addressing takes four CPU cycles. By the time the scroll register receives the write on the fourth cycle, the PPU has advanced twelve dots. OAM DMA has its own timing path. It uses direct CPU reads to copy 256 bytes, then queues 513 or 514 halt cycles. [Scroll-write timing check](ACCURACY_IMPROVEMENTS.md#graphics-and-mapper-checks) · [OAM DMA](../src/ppu.js#L853-L872)

### The frame loop

`NES.frame()` can finish the current CPU step after the PPU delivers a frame. Each step accounts for its own PPU and mapper clocks, so the old external scheduler, `NES.catchUp()`, is empty. With sound enabled, the loop passes the elapsed cycles to the APU. [Frame loop](../src/nes.js#L155-L181)

```javascript
ppu.startFrame();

while (!ppu.frameComplete && !this.break) {
  const cpuCycles = cpu.step();
  if (emulateSound) {
    papu.clockFrameCounter(cpuCycles);
  }
}
```

At the start of scanline 240, `sendFrame()` passes the 256 × 240 RGB framebuffer to `nes.ui.writeFrame`, wired to the frontend's `onFrame`. The browser animation loop converts the copied pixels to opaque RGBA and calls `putImageData()`. NTSC VBlank starts separately at dot 1 of line 241. [Frame handoff](../src/ppu.js#L1395-L1407) · [Frontend copy](../src/nes-init.js#L88-L92) · [Canvas output](../src/nes-init.js#L326-L335)

## 3. AudioWorklet Pipeline

The emulator generates stereo samples on the main thread. An AudioWorklet consumes queued samples on the audio rendering thread, so playback can continue through a main-thread pause while samples remain in the ring. The APU uses the browser's sample rate, and the audio context requests the `playback` latency hint. [Audio initialization](../src/nes-init.js#L127-L136)

```text
Main thread     APU.sample() → onAudioSample() → stereo batch → postMessage()
                                                                    ↓
Audio thread    destination ← gain node ← process() ← stereo ring buffer
```

- **Batching and ring capacity.** The main thread sends 4,096 samples per channel when a batch fills and flushes any partial batch at the end of an emulation update. The frontend configures the worklet with 8,192 slots per channel. The indices wrap with a bitmask, with one slot reserved to distinguish a full ring from an empty one. [Sample batching](../src/nes-init.js#L93-L103) · [Ring writes](../src/nes-init.js#L143-L165) · [Message format](../src/nes-init.js#L259-L271)
- **Queue target and prefill.** The main thread estimates consumption from elapsed `audioCtx.currentTime` and the sample rate. It counts posted and still-batched samples toward an 80 ms target. At boot it runs up to eight emulated frames to prefill the queue. During normal playback it can run up to four extra frames per animation update. [Limits](../src/nes-init.js#L11-L15) · [Queue estimate](../src/nes-init.js#L221-L257) · [Animation loop](../src/nes-init.js#L313-L324) · [Prefill](../src/nes-init.js#L447-L453)
- **Underruns and overruns.** If a render block runs short, the worklet fades its last available sample toward zero over the rest of that block. A block that starts empty produces silence. If a write would overtake the read index, the worklet drops the oldest unread sample. [Worklet processor](../src/nes-init.js#L152-L202)

## 4. Expansion Audio Mixing

Each expansion board owns its sound registers and synthesis. The APU handles clocking registered sources and mixing them into the browser's stereo output.

1. Loading a ROM clears the previous cartridge's expansion sources. A mapper registers its sound module with `papu.setExpansionAudioSource(name, source)`. A source supplies `getSample()` to contribute audio and can implement `clock(cycles)` to advance its internal state. [ROM load](../src/nes.js#L224-L239) · [Source registration](../src/apu.js#L831-L841)
2. With sound enabled, the APU calls `source.clock(1)` for each elapsed CPU cycle when the source implements it. The MMC5 and Sunsoft 5B mapper CPU hooks also clock their registered audio object. [APU clock](../src/apu.js#L1065-L1080) · [MMC5](../src/mappers/mapper005.js#L694-L705) · [Sunsoft 5B](../src/mappers/mapper069.js#L413-L424)
3. When the expansion channel is active, the APU sums the sources' `getSample()` values, applies the expansion channel's left and right panning weights, and adds the result to the native mix before DC removal. [Stereo mix](../src/apu.js#L1121-L1145)

| Mapper | Module | Status |
| :--- | :--- | :--- |
| 69 (Sunsoft 5B) | `Sunsoft5BAudio` | Synthesizes three tone channels with noise and envelope control. [Generator and sample output](../src/mappers/mapper069.js#L205-L249) |
| 5 (MMC5) | `Mmc5Audio` | Stores audio register writes. Its clock method is empty and `getSample()` returns zero. [Register and sample methods](../src/mappers/mapper005.js#L3-L42) |

## 5. Debug Snapshot (F9)

F9 requests a console dump at dot 0 of the configured scanline (241 by default). On NTSC this is one dot before VBlank flag assertion. To compare with Mesen, use the same ROM and match the scanline and dot. [Frontend trigger](../src/nes-init.js#L109-L122) · [Snapshot sections](../debug/debug.js#L39-L65)

- **PPU registers and scroll.** The dump prints control and mask bits, the current and temporary VRAM addresses (`v` and `t`), fine X and the write toggle. The displayed PPUSTATUS comes from the CPU's debug memory mirror. Displaying PPUDATA performs a live `readVRAM(v)`, which can advance mapper state. [Register dump](../debug/debug.js#L93-L146)
- **Graphics memory.** The dump samples two tile rows and the attribute table from each nametable, prints the palette and the first eight OAM entries, and decodes the first two sprites. The CHR section reads 64 bytes at each pattern-table base directly from `ppu.vramMem`. A mapper's active CHR banks can contain different bytes. [CHR samples](../debug/debug.js#L70-L88) · [Nametables](../debug/debug.js#L159-L210) · [Palette and OAM](../debug/debug.js#L219-L294)
- **MMC5 state.** For `Mapper005`, the formatter lists PRG/CHR modes and banks, ExRAM, fill and split settings, IRQ and multiplier registers, and internal timing fields. Some legacy field names yield defaults. The formatter's audio section expects `mmc5Audio`, while the current mapper stores `_audio`. In the browser console, `nes.mmap.toJSON().mapper005` exposes the mapper's bank and timing state and `nes.mmap.toJSON().mapper005.audio` exposes its saved audio registers. [MMC5 formatter](../debug/debug.js#L301-L485) · [Serialized MMC5 fields](../src/mappers/mapper005.js#L874-L926) · [Debug guide](DEBUG_INTEGRATION.md)
