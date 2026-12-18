# PROTEUS
### A Reconfigurable Cellular Processor Architecture — after John Conway

*Anything, anywhere — an open fabric shaped by configuration.*

**Technical Architecture Specification · Revision 3.48**

> **Design philosophy.** Trade-offs are central to Proteus, and everything in it can be shaped by need. Neither a single cell format nor homogeneity is mandatory: where a product requires it, cell variants or, for example for memory, a separate RAM texture can be designed. What every cell and texture must be is **programmable** and **repeatable**, so that the fabric stays a regular structure one toolchain can target.

> **Vision: anything, anywhere.** Proteus aims at an open fabric that can become anything and be placed anywhere. *Anything:* the same cells can be configured at boot as a minimal CPU, GPU and RAM, a controller or an accelerator, under whichever instruction set the implementer chooses. *Anywhere:* the fabric is not tied to a material or a size. It can be a small chip, a large die or, in principle, a thin film laminated onto or built into everyday surfaces — walls, curtains, panels, vehicle bodies or metal surfaces — cut to size, where work spread over a wide area is expected to run cool and on little energy. Faulty or cut-off cells are left out instead of discarding the whole. None of this is claimed as proven; it is the direction the architecture is designed to allow, and each step has its price (Section 1.3).

> **The author's candid view.** *"It only crossed my mind, but AI elevated it. My quiet hope is that one day the ordinary surfaces around us — a wall, a curtain, the objects of everyday life — might also be able to compute."*

**Abstract.** Proteus is a processor architecture built from regularly repeated cell structures rather than from an assembly of separately designed functional blocks. No region of the general fabric is permanently fabricated as an ALU, a cache, a graphics processor or a memory controller. Compute, memory, routing, VRAM and I/O are roles that groups of cells take on at boot through a verified configuration; in the recommended default, the configuration does not change while the device is running. The architecture is derived from the cellular-automaton principle, best known through John Conway's Game of Life: repeated cells, local neighbour connectivity in the data plane by default, no required central controller, and complex behaviour emerging from configuration rather than from the cells themselves.

*This is a theoretical vision document; it defines the architecture at the logical level and contains no numerical assumptions. Statements about cost, heat, power and speed are predictions, not proven results. Quantities, performance figures and electrical characteristics are implementation-defined.*

© 2026 Proteus contributors · [CERN-OHL-P v2](LICENSE)

---

# 1. Purpose and Design Philosophy

## 1.1 What Proteus is

Proteus is a processor architecture built from regularly repeated cell structures rather than from an assembly of separately designed functional blocks. No region of the general fabric is permanently fabricated as an ALU, a cache, a graphics processor or a memory controller. Compute, memory, routing, VRAM and I/O are roles that groups of cells take on through configuration. As the recommended default, the configuration is loaded from a verified image at boot and does not change while the device is running (Section 3.2).

> Repeat cell structures regularly during manufacturing; configure and connect the cells at boot with a verified configuration, and so build the computational architecture the product needs.

The objective is a minimal architecture: simple, regular and scalable physical resources, shaped for the purpose of the particular product. A Proteus device may be very small and low-cost, or large and high-capacity; optimised for low power, parallel processing, graphics, matrix work or industrial control; or configured as a general-purpose fabric. The architecture does not require every implementation to provide every capability.

## 1.2 Origin

The idea was inspired by the episode "Are We Real?" of the documentary series *What We Still Don't Know*, presented by Martin Rees (Channel 4), in which John Conway describes the Game of Life. The conceptual origin of the architecture is John Conway's Game of Life: a grid of identical cells, each following the same simple rule by looking only at its neighbours. Arbitrarily complex behaviour, including a Turing-complete computer, can emerge from such a grid. Proteus inverts the direction of that result. Rather than showing that a computer can emerge from a fixed rule, it asks what a chip looks like if it is designed from the outset to be that substrate: a grid whose cells take their role from configuration. The "computer" is then the loaded configuration itself.

The behaviour taken most directly from the Game of Life is activation by a signal from a neighbour. In the Game of Life a cell's state changes according to its neighbours; in Proteus, too, a working region wakes its neighbour with a signal when load rises, and activity spreads across the fabric (Section 2.7).

What is not taken is the structure changing by itself while running. In the Game of Life the pattern re-forms at every step. In a processor, changing the structure during operation is dangerous and not recommended: it undermines stability and can cause crashes. In the recommended design, therefore, the only thing that changes is which region is active; the structure itself is built at boot and stays fixed throughout operation (Section 3.2).

The name follows from this. Proteus is the shape-shifting sea god of Greek myth. The silicon has no permanent form of its own; what it is at any moment is a property of configuration, not of fabrication.

## 1.3 Trade-offs are the governing principle

No physical architecture is best under all conditions, and Proteus does not pretend to be. Every decision in this document is stated as a choice with two sides: switch resistance against topological freedom, composition depth against fixed-instruction speed, compact placement against thermal headroom, data width against capacity, configuration flexibility against verifiability.

A trade-off here is not a compromise; it is a route deliberately chosen to reach a goal within the limits physics allows. Two consequences follow. Wherever physics admits more than one route, the architecture admits all of them and leaves the choice to the product. And the architecture makes no claim to a single best configuration: the best configuration is the one that reaches the product's goal with the means available, and that differs by product, process and workload. Limits that are genuinely physical, such as propagation speed, heat removal or die area, are treated as the boundary within which choices are made.

**Essentials and recommended defaults.** This document has only three essentials: cells and textures are **programmable** and **repeatable**, and their function is **determined by configuration**. Everything else is a recommended default; the manufacturer may choose differently according to the trade-off and the need.

This document does not assume today's common manufacturing conventions (a round wafer, a rectangular die, planar placement, a particular material) as requirements of the architecture; which of them is used is left to the manufacturer. Different choices may, in principle, offer a variety of advantages, depending on the preference and the product.

## 1.4 Homogeneity and a single cell format are not mandatory

Homogeneity is a default, not a goal. The architecture requires neither a single cell format nor a fully homogeneous fabric. Variation is allowed at two levels:

* **Cell variants.** Where the product requires it, cells may differ in storage depth, switch drive strength, compute-element width or process variant.
* **Different cell textures.** Regions of the fabric may be built from a cell texture designed specifically for that region's job. In a memory-heavy product, for example, a dense RAM texture can be placed beside or between regions of general cells. Memory is then provided by a texture optimised for memory instead of being emulated by a general cell. The non-volatile memory holding the configuration can likewise be a separate texture (Section 3.2).

In every case, the essential (Section 1.3) is that every cell and every texture has these two properties:

* **Programmable.** Its connections, width and allocation to regions are set by configuration, not fixed by its layout; its role is set by configuration within what its texture type allows. A separate RAM texture also connects to its neighbours through switched connections and takes part in the same BUSY / IDLE / FAULT state model and the same control network. A single toolchain can therefore target any mix of cells and textures the product provides.
* **Repeatable.** Variants and textures are defined as a small, enumerated set laid out in regular tiles. The toolchain, verification and test treat the fabric as a repetition of known units rather than as a unique floorplan.

**Trade-off.** A separate texture gains density and efficiency at its own job. The price is flexibility: a RAM texture cannot become a compute cell, so the compute-to-memory ratio is partly fixed at manufacture. Each new variant or texture also adds verification, test and toolchain complexity. The purpose of the product decides: a product where memory density is decisive may choose a separate RAM texture; a product where flexibility is decisive may stay with a fully homogeneous fabric.

The recommended design has two fixed structures: the reserved boot cells and the Shadow Control Network (Section 3). They exist to start and coordinate the configurable fabric; if they depended on that fabric themselves, the dependency would be circular. The manufacturer may choose a different start-up and control path, especially in very small chips.

## 1.5 Simplicity in manufacturing

The architecture makes no cost claim. Its aim is twofold:

* **A small design should be possible even for the simplest chip.** It should be possible to define a device that works with a few cells, a small boot block and a single cell texture. The architecture does not require capability that will not be used to be put into silicon.
* **Manufacturing should be as simple as possible.** Repeated cells, few textures and regular tiling reduce design, verification, test and layout to the repetition of units designed once. The ability to leave faulty cells out of the configuration also prevents small manufacturing defects from making the whole chip unusable. Obtaining chips of different sizes from the same wafer by dicing is also part of this simplicity (Section 2.10).

**Trade-off.** Simplicity is balanced against performance and density. Each new cell variant or texture gains efficiency at a particular job but complicates design and manufacturing. How much simplicity to give up is decided by the purpose of the product.

## 1.6 Open design

Proteus is an open machine design, published for the common use of humanity. The architecture is licensed under the **CERN Open Hardware Licence – Permissive (CERN-OHL-P v2)**. Anyone may study, use, modify, manufacture and sell the design, and use it in open or closed products. No permission, fee or contact is needed to use it; the licence's only condition is that copyright and licence notices are preserved. The design is provided "as is", without any warranty.

**Licence notice.** © 2026 Proteus contributors. Licensed under CERN-OHL-P v2. Licence text: https://cern-ohl.web.cern.ch

Proteus does not compete with anyone on price. The architecture can be defined at the very smallest scale; the cost of an implementation depends on the product, the manufacturing process and the volume, and these choices belong to the implementer. The value of the design lies in being a common foundation that anyone can build freely.

Publishing this document openly also places the ideas it contains on public record as prior art.

**A vision design.** Proteus is not a standard; it is a vision design. This document sets out the principles of the machine. Compatibility, interoperability between implementations, whether a product counts as "Proteus compatible" and how versions are managed are matters for manufacturers and companies; this document neither defines nor binds them.

**An entirely theoretical document.** Nothing in this document has been proven or measured. Every statement about cost, heat, temperature, power, speed, efficiency and security, including those described as advantages, is a prediction only. Whether they hold can be known only when a specific implementation is designed and measured.

# 2. The Cellular Fabric

## 2.1 The base cell

Each cell is conceptually square, with four switched connections to its neighbours (N, S, E, W) and an internal transistor and switching structure. The configurable element is not the cell interior but the switches: configuration sets which edge connections are enabled (connected) and which role the cell plays.

![Figure 1 — The base cell. All four edges are switched connection points to neighbouring cells; these switches are what change state during configuration.](fig1_base_cell.png){.narrow}

The cell is the most consequential design decision in an implementation, because every square micrometre, picojoule and picosecond inside it is multiplied by the array size. The three most important properties are **area** (which sets total capacity and includes configuration-state storage), **switching delay and on-resistance** (which accumulate in every multi-cell operation) and **leakage** (paid by every cell whether active or not). The cell should also tile cleanly; a slightly larger cell that tiles without irregularity is usually the better choice.

## 2.2 Local connectivity, no central bus

By default, every cell communicates only with its immediate neighbours and no central chip-wide bus is needed. By default this avoids a physical routing bottleneck, a point of contention and a shared path through which unrelated workloads could observe one another; a product may still choose shared buses (below). Data that stays local passes through few switches, which is the fastest and lowest-energy case. Distance is the honest cost: a value crossing many cells accumulates delay and energy at every hop. Placement is therefore a first-order concern for the toolchain, not an afterthought.

**Fixed wires and buses.** According to the trade-off, and depending on the manufacturer and the need, fixed wires and buses can also be added to the fabric. Traffic between distant regions then does not pass cell by cell through switch chains; especially on large silicon, wire delay is reduced.

* **Point-to-point fixed channels:** connect only two regions directly and do not compromise isolation.
* **Shared bus:** many regions use the same path. It gains speed and convenience, but because it creates a common path between regions it weakens isolation and side-channel protection.

Which is used, where and at what width depends on the design.

## 2.3 Roles belong to groups of cells

A single cell on its own is not a compute unit or a memory word. Roles are realised by groups of cells configured to work together:

* **Compute** — cells wired into a network that transforms data as it passes through.
* **Memory** — cells that hold state, placed beside the compute that uses it.
* **Routing** — cells that carry data between regions without transforming it.
* **I/O** — cells that interface to external memory, peripherals or other devices.
* **VRAM** — memory configured for graphics access patterns.
* **Control** — the region that sequences execution at runtime and handles fault reports (Section 3.4).

![Figure 2 — Five roles of the identical base cell. The letters show the role the configuration has assigned, not a different physical structure.](fig3_cell_roles.png)

Extending the same configurable cell beyond compute and routing to memory and I/O turns the compute-to-memory ratio from a value fixed at manufacture into a variable chosen in each product's configuration. The price is that a cell serving both roles is optimal at neither. Fabric memory is for working data next to compute; it does not replace bulk external memory. In products where memory density matters, that price can be met with a separate RAM texture as defined in Section 1.4.

## 2.4 Zoning, boundaries and cell state

Zone boundaries are switch states, not structures. A **hard boundary** forms where the connection across a switch is left disabled; a **soft boundary** forms where routing and I/O cells carry data without computing. Zones can therefore take any shape the connectivity allows; their shapes are decided when the configuration is designed and built at boot.

Each cell determines its own state: **BUSY**, **IDLE** or **FAULT**. These states are used for power management, fault handling and observation; in the recommended default, roles do not change at runtime.

The recommended default is static zoning: the layout is built at boot and stays the same until the next verified boot. Timing can therefore be characterised once, leaving whatever margin the product needs (including for cells replaced around faults), and the fragmentation and allocation-failure problems of runtime allocation are avoided. This is a recommended default, not a requirement. When the device restarts, all cells are cleared; a new configuration never inherits its predecessor's data.

## 2.5 Data width, core count, memory and clocking

* **No fixed word size.** A value's width is the number of cells wired together to carry it: 4, 8, 32 or 512 bits. Narrow data consumes proportionally fewer resources; wide data needs no multi-precision emulation. Width consumes cells in proportion to itself; the right width is the narrowest that meets the precision requirement.
* **No fixed core count.** How many cores the cells configured as a processor form, and the bit width and clock speed of each core, are decided by configuration, not at manufacture. Cores of different widths and speeds can run side by side on the same chip: for example a single 8-bit control core at a low frequency, four 64-bit cores at a high frequency and hundreds of small 4-bit compute units. The more cores there are, the fewer cells each one gets; this too is a trade-off.
* **Memory beside compute.** Working data sits physically next to the structure that uses it; intermediate values need not enter a shared path. Bulk storage stays behind the external memory interface.
* **Clock model.** Global, regional or fully asynchronous. In the asynchronous model a cell activates when its neighbour marks data as valid and acknowledges when it has taken it; an IDLE cell receives no signal and consumes no dynamic power. Which clock model is chosen depends on the design. Asynchronous operation suits the architecture better; its verification, and the tools needed for it, belong to the manufacturer. For frequency, see Section 2.6.

## 2.6 There is no speed standard; frequency depends on geometry

No single clock speed is defined for Proteus. How fast a region can run is set by the geometry the configuration gives it: the number of cells and switches on the structure's longest path, the distance between regions and the data width. A short, compact structure runs at a high frequency; a long, spread-out structure runs at a lower one. Under the regional clock model each region can run at its own frequency; under the asynchronous model each structure has its own latency instead of a frequency. A Proteus chip is therefore described not by a single "MHz" figure but by values such as cell and switch delay, latency per structure, energy per operation and throughput.

**Clock domain crossing.** When two regions running at different speeds exchange data, a synchronising structure is needed at the boundary; this is usually a small buffer (FIFO) or a handshake. Without it, data can be corrupted. In the asynchronous model there are no clock domains, so this problem does not arise. Trade-off: each crossing costs a few cells and some latency; many small regions at different speeds mean many crossings. It is therefore recommended to choose clock domains so that they coincide with natural boundaries in the workload (for example between the stages of a pipeline).

**Thermal opportunity (a prediction, not a measured result).** Because the region layout is set by configuration, heat may be designed too. Heavily active compute regions can be placed far apart, idle or lightly active memory regions can be placed between them, and the same work can be spread over a larger area and run at lower density. In Proteus the location of the hot spot can become a design choice. Because configuration is loaded only at boot, this thermal layout is decided at design time and stays the same throughout operation.

**Trade-off.** Spreading lowers heat density but lengthens paths and lowers frequency. Longer paths can also increase the total energy spent on the same work: density falls while total heat may rise. Compacting raises frequency but creates hot spots. Which balance is chosen depends on the product's cooling and its speed requirement.

## 2.7 Partial operation and load-driven wake-up

The chip does not have to run at full load all the time. Some of the structures built at boot can work while others sleep. A sleeping region is configured, merely inactive; it is expected to draw little or no dynamic power, and with power gating its leakage can also be reduced.

Wake-up happens by propagation. When load rises, a working region sends data or a wake signal to its neighbour; that signal activates the next region in the same way as the handshake in the asynchronous model. When load falls, regions go back to sleep in turn. The same principle applies between chips: several Proteus chips can wake one another according to load. If the clock model allows it, the clock speed of a region may also be adjusted according to load, within the limits set by its geometry (Section 2.6). Whether and how this is done is left to the product.

This is not reconfiguration. The roles and connections of the regions were built at boot and do not change; only which region is active changes.

**Energy efficiency.** Unused cells do no work and therefore consume no dynamic power; with power gating their leakage can also be reduced. The energy the chip spends is thus expected to be proportional to the number of cells working at that moment, not to the total number of cells. This is a prediction; the real gain can be known only when a specific implementation is measured.

**Trade-off.** Wake-up has a latency: the deeper the power gating, the greater the saving and the slower the wake-up. Standby regions also occupy area while they sleep. How many standby regions to build and how deeply to put them to sleep is chosen according to the product's power and response-time needs.

## 2.8 Compute, memory and storage on one die

The von Neumann bottleneck arises from the narrow, long path between processor and memory. In Proteus this bottleneck can, in theory, be reduced at small scale: compute, a RAM texture and a non-volatile storage texture (for example embedded flash, MRAM or ReRAM) can sit side by side on the same die. There is no memory interface leaving the chip, internal paths are built as wide as needed, and data sits next to the structure that uses it. Adding non-volatile storage to the computer in Example A gives a complete computer on a single chip with no external data bus.

**Trade-off.** This gain holds as long as the working data fits on the chip; the bottleneck returns when data that does not fit has to go off-chip. The size of the gain can only be known once a specific implementation is measured. The capacity of a non-volatile storage texture is limited by area and process; because its write endurance is limited, it replaces storage, not RAM. If a large memory region is placed far from compute, wire delay returns. All of these are matters of the capacity, process and geometry chosen for each product, not of the architecture.

## 2.9 Vertical stacking (3D)

Thanks to partial operation (Section 2.7) and designable heat (Section 2.6), the heat density of Proteus silicon is expected to be lower, which may make it possible to stack layers on top of one another. Stacking raises heat per unit of footprint, so it limits how many regions can be active at the same time. In addition to their four neighbours (N, S, E, W), cells can connect to neighbours above and below (Up / Down). Every neighbour-based mechanism, such as role assignment, zoning, the state model and wake-up, is intended to carry over into three dimensions in principle; none of this is mandatory.

**Vertical connectivity depends on the design.** There are two routes, which can also be combined:

* **At cell level:** each cell has switched connections on its Up / Down edges; a vertical path is built by configuration, like a horizontal one.
* **Dedicated wires and buses:** fixed vertical wires or wide buses between layers, built with TSV or hybrid bonding.

**Gains.**

* **Short paths:** a cell directly above is micrometres away; a cell a thousand positions away laterally is millimetres away. Vertical connections reduce wire delay.
* **Memory above compute:** a RAM or storage layer can be placed directly above a compute layer. This strengthens the idea of memory and storage on one die in Section 2.8.
* **Capacity:** capacity can be increased by adding layers without enlarging the footprint.

![Figure 3 — Vertical stacking: Up / Down connections are added to the cells (left); heavily active regions are placed on the outer layers where heat escapes easily, lightly active memory regions on the inner layers (right).](fig9_3d_stacking.png)

**Thermal placement.** Heat escapes poorly from inner layers. Heavily active compute regions are therefore placed on the outer layers where heat is removed, and lightly active memory and storage regions on the inner layers. This placement is decided when the configuration is designed.

**Trade-off.** Each layer complicates manufacturing and increases yield risk and cost. The density of vertical connections is limited by TSV or bonding pitch. Total heat cannot exceed what the package and cooling can remove; not all layers can run at full load at the same time. How many layers to use and how to build the vertical connections is chosen according to need and design.

### Asymmetric stacking (option)

Stacking does not have to be the same across the whole fabric. Compute is hot, while memory produces very little heat per watt; an asymmetric layout can therefore be chosen: compute regions stay single-layer and pass their heat directly to the heat sink, while memory regions rise as multi-layer towers. Similar arrangements exist today, such as the multi-layer HBM memory beside GPUs and cache layers stacked on top of processors.

For the von Neumann bottleneck, what matters is not vertical but lateral distance. The distance between layers is measured in micrometres; but if memory is gathered entirely on one side of the chip, the far end of the compute region is millimetres away from it. Bandwidth is set by the length of the boundary between compute and memory. Interleaving memory towers between compute regions (as a checkerboard or in stripes) gives every compute region its own multi-layer memory and can reduce the bottleneck.

![Figure 4 — Asymmetric stacking: single-layer compute regions pass their heat to the heat sink; multi-layer memory towers interleaved between them are reached by short lateral paths.](fig_asym_stack.png){.ex}

**Trade-off.** This is an option, not a requirement; it should not force the design. Multi-layer memory towers increase capacity and bandwidth, but every layer adds a manufacturing step, yield risk and cost. Interleaving shortens paths but complicates heat paths and layout; gathering memory on one side simplifies manufacturing at the cost of longer paths. The height difference between towers and single-layer compute may require an extra structure (for example filler silicon) to contact the heat sink. Manufacturing layers separately and bonding them together (hybrid bonding) is today's practical route; growing layers within the same silicon (monolithic 3D) is still at the research stage. Which arrangement to choose is decided by the product's need, its cooling and the manufacturing process; a flat, single-layer design is always a valid choice as well.

## 2.10 Sizing by dicing

The fabric is a repetition of the same tile. If each tile is designed to work on its own, the same silicon wafer can be cut into chips of the desired size: one tile becomes a small IoT chip, four tiles a controller, dozens of tiles a large processor. All of them come from the same mask set and the same wafer; the possible sizes are planned in the mask design (where cuts are intended), and which of them is used is decided at dicing. On silicon, the cut lines are planned in advance. On a wide-area, flexible fabric-like material (Example G), a cut could in principle be made anywhere along tile boundaries; cells damaged by the cut are treated as faulty cells (Section 5.3). Both cases are options, not requirements. The geometry of the wafer or base is not a requirement of this document either; depending on the material and the manufacturing technique, it need not, in principle, be round, and the choice is left to the manufacturer.

![Figure 5 — Chips of different sizes from the same wafer: cuts of 1, 2×2 and 4×4 tiles.](fig_dicing.png){.ex}

Recommended for each tile:

* **Its own boot cells and control-network segment:** every piece that is cut off can boot on its own.
* **Area-array bond points (flip-chip):** bond points placed only at the edges would be lost when cutting.
* **A seal ring or scribe lane at each boundary where a cut is intended:** protection against cracks and moisture during dicing. Boundaries that stay uncut keep their neighbour connections.
* **Connections left disabled at a cut edge:** a cell whose neighbour has been cut away does not connect into empty space.
* **Independent power and clock input.**

**Trade-off.** Smaller tiles give more size options, but the share of infrastructure repeated in every tile (boot, control, seal ring, bond points) grows. Larger tiles reduce that share, but the smallest chip that can be cut grows. Fixed wires and buses that cross tile boundaries (Section 2.2) are severed by dicing; it is therefore recommended that they stay within a tile or are planned along the cut lines. Tile size and dicing options are left to the manufacturer.

# 3. Configuration, Control and Security

## 3.1 Boot

At power-on, general-purpose cells have no role and no defined switch state. The reserved boot cells are the exception: their role is fixed at manufacture, so they are working the instant power is applied. They select the configuration source, verify its signature and distribute the configuration, bringing the fabric from an undefined to an operational state:

`POWER ON → BOOT CELLS → SOURCE SELECTION → SIGNATURE CHAIN VERIFICATION → ROLE ASSIGNMENT → ROUTING → ACTIVE FABRIC`

## 3.2 Configuration source, signature and loading

**Recommended default: boot only.** Configuration is loaded at boot and is not changed while the device is running; in this default, `CONFIG` is rejected in the run phase. To change the configuration, a new signed image is provided and the device restarted. Changing it at runtime is dangerous and not recommended (reasons below); choosing a different path is the manufacturer's decision and responsibility.

**Two sources.**

* **Internal non-volatile memory (optional).** The configuration can be held pre-programmed in a separate non-volatile memory texture inside the chip. The device then boots on its own, the instant power is applied, without external flash.
* **External source.** The configuration can be read from external flash memory or from an interface. A valid external configuration overrides the internal memory; field updates are made this way.

The selection order is as follows: if a valid external configuration is present, it is loaded. If verification of the external configuration fails, it is rejected and the device boots from internal memory. If no valid source exists at all, the device does not boot; it waits in a safe state and reports the fault.

**Signature chain (recommended security model).** In the recommended model, whatever its source, the configuration is **verified before it is applied**. The model resembles BIOS and Secure Boot in computers:

1. A hash of the chip manufacturer's **root key** is written into the chip at manufacture, permanently and immutably.
2. The root key signs the **key of the company (vendor)** that programs the device.
3. The vendor's key signs the **configuration**.

The boot cells verify the chain starting from the root; if any link is invalid, the configuration is rejected. Updates arrive signed by the vendor, like BIOS updates. If a vendor key leaks, the chip manufacturer signs a new vendor key with the root key and the old key is revoked, so a single leak does not leave the whole series permanently insecure.

**Rollback protection.** Every configuration and every vendor key carries a version number. The chip keeps the highest version it has accepted in a non-volatile counter and rejects any lower version, even with a valid signature. An old configuration with a known vulnerability therefore cannot be loaded again. The key structure and verification method are left to the manufacturer.

**Why there are no runtime changes.** A path that can change the hardware at runtime is:

* **For security,** an attack surface: compromising it means changing the hardware itself.
* **For verification,** a requirement to test every possible intermediate state as a separate circuit; a fixed configuration, by contrast, is characterised once and may be easier to certify.
* **For predictability,** a dependency of timing on whatever else happens to be running.
* **For stability,** dangerous: changing a running structure undermines stability and can cause crashes.

**Trade-offs.** Internal non-volatile memory removes an external part, but it occupies area and is not available in every process. An external source makes field updates possible, but it is an attack vector; that vector is closed by the signature chain and the version counter. Boot-only configuration prevents the device from adapting instantly to its workload; in exchange it gives hardware that is verified once and does not change during operation. The isolation properties in Section 3.5 also rest on this fixedness and on the configuration being trustworthy.

## 3.3 Shadow Control Network

In the recommended design, two planes are kept separate. The **data plane** is the configured topology that carries computation. The **Shadow Control Network** is a persistent, independent channel that carries the configuration and verification data at boot, and mainly fault reports and telemetry at runtime. In the recommended default, it accepts no configuration commands at runtime. Because it does not depend on the configurable fabric, it remains usable when a region has faulted.

The width of the network is left to the manufacturer. The time to load the configuration, and therefore the boot time, scales roughly as (number of cells × bits per cell) ÷ control-network bandwidth.

## 3.4 Who coordinates

The architecture does not require a central controller. In the recommended model, decisions are made at three levels:

1. **The toolchain**, before the device runs, decides structure, width, replication and placement. How many cells an operation occupies is an outcome of compilation.
2. **The control region**, while the device runs, sequences execution (which structure runs when), monitors state and handles fault reports. In the recommended default, it does not change the configuration. It is itself a configured region, sized to the product's needs.
3. **The cells themselves** determine their own state and, under the asynchronous model, their own activation. The control region requests; it cannot override a BUSY cell.

The Shadow Control Network is the channel between these levels: it carries decisions, it does not make them.

## 3.5 Isolation, traps and context

The items below are recommended defaults; none is mandatory, and a manufacturer may choose differently.

* **Isolation by topology.** Unless a configuration explicitly builds a routing bridge, there is no physical data path between regions assigned to different workloads. With no shared cache and no shared bus, side channels that rely on those shared resources are avoided by construction; other channels, such as the power network, heat and the silicon substrate, remain physically shared and are not addressed by topology.
* **Traps.** A region that encounters a logical fault halts and reports its state over the Shadow Control Network without affecting other regions. Physical faults are handled differently: faulty cells are recorded and left out of the configuration at the next boot. The configuration's signature covers the logical configuration; mapping around cells recorded as faulty is a separate, verified step whose method is left to the manufacturer.
* **Standby region.** A copy of a critical region can be built at boot as a standby and kept asleep (Section 2.7). When a FAULT occurs in the main region, the control region switches the work to the standby, which wakes up; the device can continue without a restart. The standby continues from its last saved state (a checkpoint) or restarts the work; the method is left to the product. No structure changes; only which region is active changes. Trade-off: the standby region occupies area; the product decides which regions to duplicate.
* **Boot cell redundancy and recovery.** The manufacturer may, if it so chooses, build the boot cells in more than one copy. If one group is faulty, another group may start the device and, at the next boot, configure other cells to take over part of the faulty group's work, which may help limit the damage. Whether and how this is done is left to the product and has not been measured; if no working boot cell remains, the device cannot start.
* **State saving.** A region can be frozen, its intermediate state written to memory and later restored to the same region. In the recommended default, the region is not moved to other cells, since that requires reconfiguration at runtime.
* **Observability.** Probe cells placed at configuration time stream telemetry over the Shadow Control Network without loading the data plane.

# 4. Programming and Computation Model

## 4.1 A minimal instruction set

The recommended base instruction set is deliberately small: `CONFIG`, `COMPUTE`, `MOVE`, `LOAD`/`STORE`, `BRANCH` and `I/O`. The architecture does not require registers. Operands are **regions** (identified groups of cells) and **topologies**, not register numbers.

* `CONFIG` builds a structure by setting role and switch state in a target region. It is the only instruction that changes switch state; in the recommended default it is executed only at boot, from the verified image.
* `COMPUTE` runs a configured structure. It names no operation; the operation is whatever the structure was built to be.
* `MOVE` transfers values between regions; `LOAD`/`STORE` cross the external memory boundary; `I/O` reaches peripherals.
* `BRANCH` selects which configured structure runs next. In the recommended default, all paths of a branch are built at boot; the path not taken also occupies cells.

## 4.2 Complexity through composition

In the recommended approach, no opcode is added to the hardware. A more capable operation is a larger or more elaborate configured structure, such as a fused multiply-accumulate, a systolic array or a filter chain. Manufacturers may define and distribute their own libraries of composed instructions on the same silicon. The cost should be stated plainly: a composed operation is slower than a dedicated single-cycle instruction, and its speed depends on the quality of the toolchain that built it.

## 4.3 Example: 3 × 5

There is no multiplier on the die. Since 3 × 5 = 5 + (5 shifted left by one bit), the structure needed is an adder network whose second input is the same value offset by one cell. This structure multiplies by the constant 3 only; it is an illustration, not a general multiplier, and a product may build it differently. The shift is not a step in time; it is a choice of wiring. The `CONFIG` line is executed in the boot phase, the rest at runtime:

```
CONFIG  R_mul ← adder network, second input = first input offset by one position, input width 4, output width 6
MOVE    R_in  ← 0101          (5)
COMPUTE R_mul, input R_in     (x + 2x = 3x)
MOVE    R_out → R_mem         (001111 = 15)
```

A general multiplier would add conditional shift-and-add stages, one per bit of the second operand, and a wider output for wider operands. Here a 4-bit input multiplied by 3 reaches at most 45, which is why the output is 6 bits wide. For a single multiplication this structure is inefficient. The model pays for itself when data is streamed thousands of times through a structure built once at boot.

## 4.4 Where the model is strong and where it is weak

The physical topology is the computation: between stages there is no fetch, decode or register write, only propagation between neighbouring cells. The fabric supports spatial, dataflow, parallel and, where needed, sequential execution, and real configurations mix them. It suits signal processing, matrix and tensor computation, packet processing and streaming pipelines. It is weak on branch-dense code with irregular memory access, where conventional out-of-order processors with branch prediction and deep caches keep a clear advantage.

## 4.5 Scope: the machine and the software on it

Proteus is a machine design. The architecture defines the cells, textures, roles, base instructions and configuration loading.

Tools that produce configurations, emulation layers and middleware are outside the scope of the architecture. Whether they are open or closed, licensed, open source or written with AI assistance is the companies' decision and does not bind the architecture.

**Trade-off.** Even if the machine stays the same, the result depends on the tools built on it: the same operation can give very different speed and area results with two different tools.

## 4.6 Emulating other architectures and peripheral functions

Proteus is a machine. Its base instruction set is minimal and does not determine what runs on it. Because function comes from configuration, the fabric can emulate other processor architectures with a configuration built at boot: x86, ARM, RISC-V or older processors no longer in production. Compilers, operating systems and software written for those architectures can then be used; the ecosystem does not have to be built from scratch.

```
Software (x86 / ARM / RISC-V / legacy architectures, or newly written)
            ↓
Emulation configuration (built at boot, optional)
            ↓
Proteus base instructions
            ↓
Cells
```

Which architecture to emulate, which software to run, and whether to write something new for the device are decisions of the company programming the device, not of the architecture. The licensing, patent and other legal obligations these choices bring also belong to the company.

The digital side of peripheral controllers, such as wireless baseband, audio processing or network MAC logic, can be built in the same way.

These are stated as possibilities, not claims. Emulated or configured functions should be expected to be slower and less efficient than their own dedicated silicon. Everything that touches the physical world (RF, analog audio, line drivers, PHYs) still requires dedicated analog and mixed-signal circuitry.

# 5. Products, Scaling and Open Questions

## 5.1 One architecture, a chip for each need

Capacity scales with array size; the cell and its verification carry over unchanged. The silicon can be tiny or large, as needed. A Proteus chip can be designed as pure compute, pure RAM or VRAM, an industrial controller, an AI accelerator or a small computer that boots on its own. A single chip is not mandatory; a need can also be met by several chips used together.

**Material independence.** The architecture is not tied to any particular material or manufacturing process. Cells can be made in silicon and, in principle, in another technology, such as graphene. The maturing of such a technology is a matter for manufacturing, not for the architecture.

What a device becomes is decided by the array size and textures chosen at manufacture and by the configuration loaded at boot. To change the configuration, a new verified image is written and the device restarted; in the recommended default, a running device does not transform itself. None of these devices claims to outperform hardware designed specifically for the same job.

A new capability that would require new silicon in a fixed design, such as a new instruction, may, within the capacity of the fabric, be added to an existing Proteus device as a new configuration. Whether this holds in practice has not been measured. A Proteus device whose original purpose has ended may, within its capacity, be given a new configuration for a different purpose, which may extend its useful economic life. Whether this holds in practice has not been measured.

## 5.2 Example devices

The seven examples below show how the same architecture can become different devices depending on need. The examples are qualitative: they describe which regions and textures each device consists of and the trade-off it brings. This document makes no numerical assumption about cell count, area, speed or power; those values can only come from the design and measurement of a specific implementation. The drawings are not to scale.

### A — Small computer that boots on its own

Goal: a small 68000-class computer that boots on its own and holds its memory on the chip.

Structure: boot cells, a control region, a processor structure (built from general cells or emulating an existing architecture), a video and I/O region, and a RAM texture for working memory.

![Figure 6 — Example A: small computer that boots on its own.](ex_a_mini.png){.ex}

**Trade-off.** Memory can also be built from general cells, but a separate RAM texture provides the same capacity in less area; in exchange, that area cannot become compute. If memory is kept in an external chip, the Proteus chip shrinks, but the board carries one more chip. If a non-volatile storage texture is added to the same chip, the result is a computer on a single chip with no external data bus (Section 2.8).

### B — Pure compute

Goal: a compute-heavy fabric with memory kept off-chip.

Structure: almost the whole fabric is compute blocks, with routing channels between them, I/O at the edge, a small control region and boot cells. The blocks can be built as many parallel structures or as fewer processor structures.

![Figure 7 — Example B: pure compute.](ex_b_compute.png){.ex}

**Trade-off.** There is no separate memory texture. Memory built from general cells stays small, so working data lives in external memory or in a neighbouring memory chip (Example C). This is the structure with the highest compute density and the weakest memory access.

### C — Pure RAM or VRAM

Goal: a frame buffer (VRAM) for a display, or a memory chip that sits beside compute.

Structure: almost the whole fabric is RAM texture, with a small control region, boot cells and, for VRAM, a wide display port. Two banks can be used for double buffering.

![Figure 8 — Example C: VRAM device.](ex_c_memory.png){.ex}

**Trade-off.** For the same capacity, DRAM is generally denser and cheaper. This device makes sense for proximity to compute, not for bulk capacity. It is intended to be used not on its own but alongside a compute chip (Example B or E).

### D — Industrial controller

Goal: a single chip in which the safety loop, the application processor and field communication are isolated from one another.

Structure: a safety control loop, an application processor, field communication (for example Ethernet MAC and CAN), PWM and encoder units, a cryptography region, bands of idle cells separating the regions, a RAM texture and boot cells.

![Figure 9 — Example D: industrial controller.](ex_d_industrial.png){.ex}

**Trade-off.** There is no configured path between the safety region and the other regions; isolation is provided by bands of idle cells, and these bands cost area. Industrial products are often made in older, more robust processes; the chip then grows. The Ethernet PHY and CAN transceivers stay on the board.

### E — AI accelerator (NPU)

Goal: low-precision matrix computation.

Structure: an array of multiply-accumulate (MAC) units, RAM textures for weights and activations, a control region and boot cells. Throughput depends on the number of MACs and the operating frequency, and frequency depends on the geometry of the structure (Section 2.6).

![Figure 10 — Example E: AI accelerator.](ex_e_npu.png){.ex}

**Trade-off.** Variable data width pays here: a narrow MAC takes fewer cells than a wide one, so more units fit in the same fabric. A purpose-designed NPU, however, should be expected to do more work in the same area. For large models it can be built as several chips, together with a memory chip (Example C).

### F — AI system (multi-chip)

Goal: to run a large model quantized to low precision without moving its weights.

Structure: one coordinator chip and several Proteus chips. On each chip, stripes of RAM texture alternate with stripes of MACs (the interleaving of Section 2.9), so that every group of MACs sits right next to its own weights. The model's weights are divided among the chips and each part is computed where its weights are held; only activations, that is intermediate results, travel between chips. The number of chips is chosen according to the size of the model.

![Figure 11 — Example F: AI system; RAM and MAC stripes alternate on each chip and only activations travel between chips.](ex_f_ai_system.png){.ex}

**Trade-off.** Interleaving prevents the far end of the memory from being far from compute; in exchange it complicates the layout. The number of chips grows with model size, and the number and width of inter-chip channels become decisive. Working memory needs additional space. For the same capacity a RAM texture is generally less dense than DRAM; in exchange, the weights sit right next to the compute. The same idea can also be built on a single chip by stacking a RAM layer on top of the MAC layer (Section 2.9).

### G — Wide-area, low-density surface (panel or wall)

Goal: a surface that is intended to work without active cooling and can be placed on almost any area, such as a panel or a wall.

Structure: tiles joined edge to edge like a mosaic, each tile a piece of the same fabric. Each tile has its own boot cells and control-network segment (Section 2.10), so every piece that is cut off boots on its own. Compute regions are spread thinly over a large area, with routing and idle cells between them, and I/O sits around the perimeter. Each tile also has its own I/O points, or the edge cells of a cut piece take the I/O role by configuration; either way, a piece cut from the middle of the surface can still reach the outside. Possible materials, such as thin-film transistors (TFT) or a flexible substrate, are left to the manufacturer.

![Figure 12 — Example G: wide-area, low-density surface; every tile has its own boot cells, control segment and I/O points, and compute regions are spread thinly across tiles joined like a mosaic.](ex_g_surface.png){.ex}

**Trade-off.** Speed and density are given up; in exchange, spreading the work over a large area is predicted to allow operation without cooling hardware and placement on almost any surface. Long distances between active regions add wire delay and energy to every transfer, the links between tiles become decisive, and the maturity of such materials may limit what a cell can do. On a surface that can be cut, every piece needs power, so power lines would be spread as a grid, and a cut edge would need a coating against moisture and short circuits. This is a prediction, not a measured result, and none of it is mandatory.

### Summary

| Example | Main structure | Memory |
|---|---|---|
| A — Small computer | Processor structure, video and I/O | RAM texture on the chip, or external memory |
| B — Pure compute | Compute blocks | External |
| C — RAM / VRAM | RAM texture | The chip itself is memory |
| D — Industrial controller | Isolated regions and communication | RAM texture on the chip |
| E — NPU | MAC array | RAM textures on the chip |
| F — AI system | Alternating MAC and RAM stripes, several chips | RAM texture on every chip |
| G — Wide-area surface | Thinly spread compute regions across mosaic-joined tiles; routing and idle cells dominate | Optional RAM texture next to each region |

Depending on need, the same architecture ranges from a small chip to a large one, to a multi-chip system or to a wide, low-density surface. Which is chosen is a trade-off.

## 5.3 Modular structure, fault tolerance and 3D

* **Modular structure.** Several Proteus chips can be connected to one another as modules. Each module can be something different according to need: one a processor, one RAM, one storage (SSD), one an accelerator. Which modules are used and how they are connected depends on the design. Configurations are distributed across modules, faults are isolated per module, and modules can wake one another according to load (Section 2.7). Links between modules are slower than on-die neighbours, so placement across modules matters.
* **Fault tolerance.** The cost of a faulty cell is one cell's worth of capacity, not the whole die: the cell is left out of the configuration at the next boot and another cell of the same texture takes its place. The exception is the fixed infrastructure, which should be designed conservatively and screened in test.
* **Three-dimensional stacking.** Layers can be stacked; details are in Section 2.9.

## 5.4 Essentials, recommended defaults and what is left to the manufacturer

**Essentials:** programmable and repeatable cells and textures; function determined by configuration (Section 1.3).

| Recommended defaults | Left to the manufacturer |
|---|---|
| Documentation of declared exceptions (boot cells, control network) | Transistors per cell, internal design, variant and texture set (e.g. a separate RAM texture) |
| Neighbour connectivity | Interconnect strategy (pure switch fabric, point-to-point fixed channels or shared buses) |
| Configurable roles | Configuration-state storage; presence and size of an internal non-volatile memory texture |
| BUSY / IDLE / FAULT state model; configuration loaded only at boot | Clock model |
| Configuration verified by a signature chain; rollback protection | Shadow Control Network topology and width |
| Separate control and data planes | I/O, external memory interface and analog circuitry |
| Base instruction set and region-based operands | Power gating, fault recording, array size, tile size and dicing options |

The essentials and defaults define how the machine behaves, not how fast it is. Two chips that follow the same essentials can differ widely in speed, power and density; evaluation should therefore be based on the measured values of the implementation, not on the architecture. Compatibility and certification belong to manufacturers and companies (Section 1.6).

## 5.5 Relationship to prior work

Proteus is not the first architecture built on configurable cells, and none of the features described in this document is new on its own. What this document offers is a combination of these ideas under one vision. Whether this combination is more efficient than earlier architectures has not been measured.

## 5.6 Open questions

The architecture is defined at the logical level. The following are known open questions; each has established engineering treatments, but their cost in this architecture has not been measured:

* Signal integrity and buffering along long switch chains.
* Area and power cost of per-cell configuration storage.
* Transient current demand when large regions activate at once.
* Leakage in idle cells and the cost of power gating.
* Physical wiring cost of the Shadow Control Network.
* Wire delay as configurations spread across the die.

Proteus is a vision design; the answers to these questions will come from the designs and measurements of those who implement the architecture.

# 6. Glossary

| Term | Meaning |
|---|---|
| Trade-off | A deliberate choice with two sides; something is gained while something else is given up |
| Cell | The repeated basic unit of the fabric, with four (six in 3D) switched neighbour connections |
| Texture | A cell type designed for a particular job and repeated in regular tiles (e.g. RAM texture) |
| Region | A group of cells configured to work together |
| Configuration | The definition that sets the roles and switch states of the cells; loaded at boot in the recommended default |
| Boot | The start-up phase after power-on in which the configuration is selected, verified and loaded |
| BUSY / IDLE / FAULT | States each cell determines for itself: busy, idle, faulty |
| Shadow Control Network | The channel that carries configuration, fault reports and telemetry separately from the data plane |
| Data plane | The configured topology that carries computation |
| Hard / soft boundary | A boundary formed where the connection across a switch is disabled / by routing and I/O cells that do not compute |
| Toolchain | The tools that produce a configuration (synthesis, placement, routing, signing) |
| MAC | Multiply-accumulate; the basic operation of AI and signal processing |
| Quantization | Representing model weights at low precision such as 4 or 8 bits |
| TSV / hybrid bonding | Techniques for connecting stacked dies vertically |
| FIFO | First-in, first-out buffer; used at clock domain crossings |
| Clock domain crossing | Safe transfer of data between regions with different clock speeds |
| Asynchronous | Operation without a clock signal, driven by the arrival of data |
| Power gating | Cutting the power of an unused region to reduce leakage |
| Leakage | Unwanted current that flows even when a transistor is not switching |
| PHY | Physical layer; the analog circuit that turns digital data into a signal on a cable or line |
| Die | The piece of silicon that forms a single chip |
| Wafer | The silicon disc on which many dies are manufactured together |
| Tile | A repeated block of the fabric designed to work on its own; the smallest unit of dicing |
| Seal ring | A structure protecting the die edge against cracks and moisture during dicing |
| Flip-chip | A packaging technique in which bond points are spread over the whole surface instead of the edges |
| Von Neumann bottleneck | The limit on speed imposed by the narrow path between processor and memory |
| Emulation | Reproducing the behaviour of another processor architecture through configuration |
| CERN-OHL-P | CERN Open Hardware Licence – Permissive; the licence of Proteus |
