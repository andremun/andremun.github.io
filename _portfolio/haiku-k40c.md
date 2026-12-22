---
title: "haiku-k40c: A Haiku Driver for the NVIDIA Tesla K40c"
excerpt: "A hobby research project: a native Haiku kernel driver that runs a verified compute job on a Kepler GPU."
collection: portfolio
permalink: /portfolio/haiku-k40c
date: 2026-11-18
order: 5
---

I like unusual operating systems, and [Haiku](https://www.haiku-os.org/), the open-source successor to BeOS, is an interesting one. **haiku-k40c** is a hobby project that asks whether a small, native Haiku kernel driver can run a compute job on an NVIDIA Tesla K40c, a Kepler-generation (GK110B) accelerator. It can, within a deliberately narrow scope.

[View the source code and records on GitHub](https://github.com/andremun/haiku-k40c) (MIT licence)

## What it achieved

The project reached its designed scope on 18 November 2026. All three milestones passed on the physical card:

| Milestone | Date | Result |
|---|---|---|
| **S1** | 31 October 2026 | The driver ran the card's start-up script, reached video memory through its own page tables, and one channel consumed a host command |
| **S2** | 16 November 2026 | The copy engine copied a buffer in video memory |
| **S3** | 18 November 2026 | A compute job, `out[i] = in[i] + 1`, ran over 1,024 elements. The host checked every element, in two separate runs |

## How it works

The design comes from a study of Nouveau, the open-source Linux driver. Rather than port the Linux stack through a compatibility layer, the driver implements only the path that one compute job needs:

- **Traced writes.** Hardware constants cite a pinned source line, or state that they have none. A trace of the same card running under Linux serves as the reference.
- **Bounded behaviour.** A resident policy allows only the planned register writes, in order, and teardown runs after a failure.
- **Reusable tools.** The repository includes scripts for tracing Nouveau's call graph, naming registers, and comparing register traces. Most are not specific to Haiku, and may help others who port GPU drivers or study Kepler hardware.

## Limits

- Haiku runs as a QEMU guest with the card passed through by VFIO, not on bare metal.
- Buffers live in video memory owned by the driver. Direct access to host memory remains an open question.
- It is not a general compute runtime: there is no display output, no power management, and no support for other GPUs.
- AI coding agents generated most of the code. This is research code, not production code, and it is not intended for inclusion in Haiku. Check the sources before using any register value on real hardware.
