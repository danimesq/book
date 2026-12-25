# Working with ARMv7 (AArch32)

## Status and initial target

Redox ARMv7-A / AArch32 support is a development effort, not a declaration of
general ARM32 support. The initial physical target is the Orange Pi One, based
on the Allwinner H3 and Cortex-A7. QEMU is used for early integration before
physical-board validation.

The project-local target name used by this bring-up is
`armv7-unknown-redox`. It must be used consistently by the Rust target
configuration, Cargo, GCC/binutils, the Redox sysroot, package repository, and
the image builder. Its use in this document does not mean that it is already a
built-in target of every toolchain component.

## QEMU-first workflow

Use the Cortex-A7 QEMU environment to test generic AArch32 kernel and userspace
behavior before adding board-specific assumptions. The QEMU `orangepi-pc`
machine models the Allwinner H3 family and is useful for validating the H3
boot path and peripherals.

Keep results separated into these stages:

1. **Cross-build:** build the kernel, runtime, userspace, and packages for the
   selected Redox ARMv7 target using a consistent ABI and sysroot.
2. **Generic Cortex-A7 boot:** validate the bootloader-to-kernel handoff,
   memory map, exception/interrupt path, timer, initfs, and first userspace
   syscalls.
3. **H3 integration in QEMU:** validate the board boot flow, interrupt
   controller, clock/reset setup, storage, display, and input paths.
4. **Physical Orange Pi One:** create the board-specific SD-card image, capture
   serial logs, and test storage, display, input, and userspace on the actual
   hardware.

A QEMU success must not be reported as a physical Orange Pi One hardware
compatibility result.

## Boot and board-specific requirements

The initial H3 path is treated as a Sunxi SD-card boot flow. Do not assume that
a generic UEFI image or the existing x86 BIOS/UEFI disk layout is suitable for
the board. The bootloader and installer must agree on the image layout and
handoff contract.

The board integration must account for the H3's interrupt controller, clocks,
timer, pin multiplexing, storage controller, and display/input devices. Keep
generic ARMv7 kernel and userspace work separate from H3-specific drivers and
boot-image construction.

## Display mode selection

On physical H3 hardware, select a mode reported by the attached display's EDID.
Do not hardcode 1920x1080. The current preference order is:

1. 1280x720 at 60 Hz
2. 1024x576
3. 800x600
4. 640x480

Only select a mode that is actually advertised and supported by the display
driver. The preference list is a fallback order, not a claim that every board
and monitor combination supports every mode.

## First-pass software inventory

The following table records the first 15 component forks identified during the
initial repository review. Links identify the source forks; they do not certify
that the components are already ported or working on ARMv7.

| Component | Fork | Porting role / next validation |
|---|---|---|
| Package management | [danimesq/pkgutils](https://github.com/danimesq/pkgutils) | Build for AArch32, select the ARMv7 package repository, and test package operations and signature verification. |
| Rust toolchain | [danimesq/rust](https://github.com/danimesq/rust) | Add and validate the Redox ARMv7 target specification, standard library, ABI, and linker integration. |
| Cargo | [danimesq/cargo](https://github.com/danimesq/cargo) | Validate target propagation, host tools, build scripts, linker, and sysroot. |
| RFC process | [danimesq/rfcs](https://github.com/danimesq/rfcs) | Use the design process for substantial ABI, kernel-interface, or boot-contract changes. |
| User utilities | [danimesq/userutils](https://github.com/danimesq/userutils) | Test login, PTY, user/group management, and privilege operations on AArch32. |
| Orbital client | [danimesq/orbclient](https://github.com/danimesq/orbclient) | Validate Redox graphics, event, and input backends separately from host SDL. |
| Extra utilities | [danimesq/extrautils](https://github.com/danimesq/extrautils) | Review x86-only CPU probing and test filesystem and terminal utilities. |
| Games | [danimesq/games](https://github.com/danimesq/games) | Validate Orbital rendering, input, resources, and each game at runtime. |
| Desktop utilities | [danimesq/orbutils](https://github.com/danimesq/orbutils) | Test direct Orbital programs separately from cross-platform UI backends. |
| UEFI crates | [danimesq/uefi](https://github.com/danimesq/uefi) | Track ARM32 UEFI as an optional path, not a prerequisite for the initial Sunxi boot flow. |
| GCC | [danimesq/gcc](https://github.com/danimesq/gcc) | Validate Redox target configuration, ABI, sysroot, binutils, and compiler runtime. |
| Test suite | [danimesq/acid](https://github.com/danimesq/acid) | Establish architecture-aware test coverage and run it under QEMU and hardware. |
| Orbital terminal | [danimesq/orbterm](https://github.com/danimesq/orbterm) | Validate terminal, event, rendering, font, and input paths. |
| Crypto library | [danimesq/ring](https://github.com/danimesq/ring) | ARM/ARMv7 assembly exists; validate the Redox cross-build and runtime crypto tests. |
| Desktop resources | [danimesq/orbdata](https://github.com/danimesq/orbdata) | No CPU-specific code port; validate packaging, paths, and display scaling. The launcher start icon is now the vector `usr/share/icons/places/start-here.svg`. |
| Redox/Rdux logo and icon artwork | [danimesq/assets](https://github.com/danimesq/assets) | Architecture-independent artwork; `vectorized_r_logo.svg` now carries the Rdux Dux mascot, also packaged for the launcher. |
| OrbTk branding and screenshots | [danimesq/orbtk-assets](https://github.com/danimesq/orbtk-assets) | No AArch32 code port; confirm asset provenance/license before redistribution. |

### Related components

The first-page list is not the whole dependency graph. The bring-up also
tracks [danimesq/ion](https://github.com/danimesq/ion) (the shell),
[danimesq/installer](https://github.com/danimesq/installer) (image and
filesystem installation), and
[danimesq/orbital](https://github.com/danimesq/orbital) (the display server and
window manager).

More repository pages remain to be reviewed. Additional projects may need to
be forked and added to this table; this inventory is intentionally incomplete.

## Readiness criteria

A component should be called ARMv7-ready only after its target build and
relevant runtime tests pass. Where a component is architecture-independent
(such as desktop assets), record packaging and runtime-resource validation
instead of inventing a CPU-specific code port.

Keep these results distinct:

- host compilation;
- cross-compilation for the Redox ARMv7 target;
- execution in QEMU;
- execution on the physical Orange Pi One.

Only the last stage establishes a hardware result for that board.
