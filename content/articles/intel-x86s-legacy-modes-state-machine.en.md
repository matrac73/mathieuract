---
title: "Intel wants a processor that no longer boots as if it were 1978"
summary: "Intel proposes x86S, a 64-bit-only PC architecture. Seeing the instruction set as a contract and the processor as a state machine explains why these old modes weigh on the design and why they cannot simply be struck out."
hook: "A new PC still starts up like a 1978 chip; Intel proposes erasing those old modes, because everything a processor once promised, it must keep building and keep verifying."
category: "perspective"
date: "2023-05-25"
written: "2023-05"
readingMinutes: 5
course: "Architecture des systèmes numériques (2A)"
courseSlug: "architecture-des-systemes-numeriques-2a"
news:
  title: "Intel proposes x86S, an x86 architecture without 16-bit mode"
  source: "The Register"
  url: "https://www.theregister.com/2023/05/25/intel_proposes_dropping_16_bit_mode/"
  date: "2023-05-25"
---

Intel has just published a technical note and a 46-page white paper on a hypothetical architecture called x86S, where the S stands for "simplification". The idea is to remove the 16-bit operating modes and part of the 32-bit ones from future PC processors, so that they start directly in 64-bit. This is not a product: Intel is submitting the draft to hardware makers and software vendors and asking for their feedback.

## What Intel proposes to remove

Today, a 64-bit Intel processor comes out of power-on in the same state as the 8086 of 1978. It wakes up in 16-bit "real mode", and a small program has to move it to 32-bit protected mode, then to 64-bit long mode, before the operating system can do its work. With x86S, the chip would arrive in 64-bit right away.

The list of removals is precise: the 16-bit real mode inherited from the 8086, the 16-bit protected mode inherited from the 80286, the ability to run a 32-bit operating system directly on the machine, and two of the four privilege levels, "rings" 1 and 2. 32-bit applications would keep working on a 64-bit system. An old operating system, however, would have to go through a virtual machine, that is, a piece of software that imitates the old hardware.

## The instruction set is a contract

The digital systems architecture course defines the instruction set, or ISA, as the interface between software and hardware: it hides how the instructions are implemented, and it is always fixed before the processor is designed. In the course's example, each instruction begins with a 5-bit code: 2 bits to designate its format, 3 bits to designate the operation, which gives 2³ = 8 possible operations. A circuit, the decoder, turns this code into control signals for the rest of the chip.

This split has a simple consequence. Once a code means "add", every program already written relies on it. The manufacturer can redo the circuits entirely, as long as the contract is honoured. What it cannot do is remove a line from the contract without breaking the programs that use it. An instruction set that lasts therefore only grows: 16-bit, then 32-bit, then 64-bit, stacked in the same chip.

```figure
file: fig-1.en.svg
caption: The instruction set is a contract between software and circuits, and it has only grown longer
scroll: The three generations of the contract are added side by side, then x86S crosses one out and restricts another
steps:
- In 1978, the 8086 sets a first contract in 16-bit. Software relies on it without knowing the circuits.
- 32-bit comes next. The old contract stays, because existing programs must keep running.
- 64-bit is added in turn. The chip now carries three generations of promises.
- x86S proposes to remove 16-bit, keep 32-bit for applications only, and start up in 64-bit.
```

## A mode is a state, and every state has a cost

The course provides a second tool: the finite state machine. A circuit that contains k registers, that is, k one-bit memory cells, can only be in one of its 2^k combinations. At each clock tick, the next state is computed from the current state and the inputs. The course adds a requirement: the diagram must be complete, so every state has a successor, and non-contradictory, so only one successor is possible for each combination of inputs.

A processor mode is a state of this kind. Today's start-up is a path through the diagram: real mode, first transition, protected mode, second transition, long mode. Every state that is kept means drawing its transitions and verifying that no combination of inputs leads to an unplanned situation. Removing a state also removes all the arrows going into it and coming out of it.

```figure
file: fig-2.en.svg
caption: Starting a PC is a path through a state machine; x86S reduces it to a single state
scroll: The start-up states follow one another from left to right, then a direct arrow replaces them
steps:
- At power-on, the processor is in the state of the 1978 8086, 16-bit real mode.
- A start-up program triggers a first transition to 32-bit protected mode.
- A second transition leads to 64-bit long mode, the only one the operating system needs.
- With x86S, the processor arrives directly in 64-bit. The two earlier states and their transitions disappear.
```

The rings follow the same logic. Four privilege levels is exactly what two bits can count. Yet the operating system runs in ring 0 and applications in ring 3; Intel considers rings 1 and 2 unused by modern software. They are states the chip must nevertheless handle correctly.

```figure
file: fig-3.en.svg
caption: Of four privilege levels, only two are occupied
scroll: The four rings fill in according to their use, then the two empty rings fade out
steps:
- The processor provides four privilege rings, from the most protected at the centre to the least protected outside.
- The operating system occupies ring 0 and applications occupy ring 3.
- Rings 1 and 2 stay empty: modern software does not use them.
- x86S removes them. Two levels remain, the ones actually in use.
```

## What the notion does not say

Reading x86S as a contract explains Intel's method. A clause cannot be withdrawn unilaterally: you have to ask those who write the software whether anyone still uses it, hence the publication of a draft rather than the announcement of a chip. It also explains the way out. Since the ISA hides how instructions are implemented, the old contract can be honoured by software, the virtual machine, instead of by transistors.

The notion does not promise a faster processor. In the course, the clock frequency is set by the slowest stage: with 1 ns of decoding and 2 ns of computation on the same path, the period is 3 ns, or 333 MHz. Removing rarely visited states does not necessarily shorten that path, and Intel in fact puts forward no performance figure. The expected gain lies elsewhere: fewer cases to design and to verify, in the hardware as well as in the start-up software. What I take away above all is that a successful interface costs for a long time, because you can always add to it and almost never subtract from it.

## Sources

- [The Register, article on Intel's x86S proposal (25 May 2023)](https://www.theregister.com/2023/05/25/intel_proposes_dropping_16_bit_mode/)
- [Intel, "Envisioning a Simplified Intel Architecture"](https://www.intel.com/content/www/us/en/developer/articles/technical/envisioning-future-simplified-architecture.html)
- [OSnews, "Envisioning a simplified Intel x86 architecture" (20 May 2023)](https://www.osnews.com/story/136155/envisioning-a-simplified-intel-x86-architecture/)
