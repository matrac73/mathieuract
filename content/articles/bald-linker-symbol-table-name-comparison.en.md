---
title: "Bald, or why joining the pieces of a program takes time"
summary: "A new linker, Bald, claims to beat its competitors. The compilation course explains where the time goes: finding symbol names and fixing addresses, for the whole program every time."
hook: "Assembling software is slow because every piece must be read again after the smallest change; a new tool, Bald, saves time by not redoing what has not changed."
category: "perspective"
date: "2026-12-04"
written: "2026-12"
readingMinutes: 5
course: "Compilation (2A)"
courseSlug: "compilation-2a"
news:
  title: "Bald: the world's fastest linker"
  source: "Kevin Heavey (heavey.dev)"
  url: "https://heavey.dev/2026/12/04/bald/"
  date: "2026-12-04"
---

On 4 December 2026, developer Kevin Heavey released Bald, an open-source linker (MIT licence) for Linux, macOS, Windows and WebAssembly. On his own measurements, he reports links 1.56 times faster than Mold across seven Linux applications, and 1.62 times faster than Apple's tool on macOS. Bald can also reuse the work of the previous link, which is called incremental linking. Nobody other than the author has verified these figures yet.

## What a linker does

A program is written in many files. The compiler translates each one separately into an object file: machine code, but with holes in it. When `main` calls a method `setX` written elsewhere, the compiler does not know where it will sit in memory. It leaves a name, which is called a symbol.

The compilation course defines the job of the next tool: the linker aggregates object files in order to associate each symbol name with a unique address in memory. It knows only two kinds of symbols, functions and objects (areas of memory), and it ignores the source language. Once every symbol has an address, the result is an executable file.

```figure
file: fig-1.en.svg
caption: The linker connects a call to the function it refers to
scroll: The two object files meet in the linker, then the address of setX appears in the executable and in the call.
steps:
- The compiler produces two object files. In main.o, the call to setX is still just a name, with no address.
- The linker reads the symbol tables of both files and matches the name that is needed with the name that is defined.
- It places the code of setX in the executable, at a precise address.
- It finally goes back to the call and replaces the name with that address. The program can run.
```

## Names compared byte by byte

Each object file contains a symbol table. The course specifies that the names in it are character strings ended by a null character: to know their length or to compare them, you have to read them byte by byte.

Object-oriented languages make things harder. Two classes can each have a method `setX`, and a single class can have two versions that differ only in the type of the parameter. Yet the linker requires one unique name per function. The course exam therefore asks you to invent an encoding that packs the namespace, the class, the method and the types into the name. Here is one possible answer, mine: each piece is preceded by its length, and the whole thing starts with an underscore. For namespace `ns1`, class `A` and method `setX`, this gives `_3ns11A4setXi` with an integer parameter and `_3ns11A4setXf` with a float.

These two names are 13 characters long and the first 12 are identical. Telling them apart takes 13 comparisons. The course then asks the awkward question: what is the effect on the link time of a C++ program, where names are much longer and look alike almost to the end? The classic remedy is a hash: a number computed once from the name. Two different names almost always have different hashes, and comparing two numbers costs a single operation.

```figure
file: fig-2.en.svg
caption: Two nearly identical names cost 13 comparisons, two hashes cost only one
scroll: The equal signs move from left to right up to the last box, then two hashes replace the letter-by-letter comparison.
steps:
- Two versions of setX receive two symbol names of 13 characters.
- The linker compares them character by character. The first 12 are identical, so 12 comparisons decide nothing.
- The difference only shows at the 13th character, the i of the integer against the f of the float.
- With a hash computed once per name (the values here are made up), a single comparison of numbers is enough.
```

This is not a classroom detail. The design notes of Mold, the competitor Bald says it beats, state that symbol resolution is one of the most time-consuming stages, and that it amounts to throwing all the names into a hash table. The example they cite, the Chromium browser, represents 30,723 object files and about 3.4 GB to read.

## What this explains about the Bald announcement

The linker is the only stage that sees the whole program. If I modify one file, the compiler retranslates only that one, but the linker starts over: all the tables, all the names, all the addresses. This is why, as Bald's author writes, linking weighs heavily in build time, especially for the debug builds that are rebuilt constantly.

There are two ways to go faster. The first is to make each operation cheaper: this is Mold's choice, whose author calls incremental linking a hack meant to work around slowness. The second is not to redo what has not changed. Bald claims both. Its post does not explain how it does so.

The course definition shows where the difficulty lies. Each symbol has a unique address: if the modified block grows and pushes its neighbours, their addresses change, and every call that pointed to them has to be corrected. The shortcut only holds if the rest does not move. This is my reading, but it is consistent with a documented choice: Bald enables incremental linking by default only for links with debug information, not for optimized links.

```figure
file: fig-3.en.svg
caption: A single file changes, but a full link goes through the whole program again
scroll: One block lights up in the executable, then two rows show what each method redoes.
steps:
- The executable is a sequence of blocks, one per object file, each at its own addresses.
- I modify a single source file. The compiler only redoes c.o.
- A full link nevertheless reads the six files again and recomputes every address.
- An incremental link only redoes the modified block, provided the addresses of the other blocks stay the same.
```

## What to take away

The notion says where the time goes, not which tool is fastest. The ratios of 1.56 and 1.62 come from the author, on 7 and 14 links, and he himself admits that these averages hide differences from one program to another. He also writes that all existing linkers have rare but serious bugs, and he asks for help finding Bald's. That is the point to watch: a wrong address does not slow the program down, it breaks it. A linker is judged first on correctness, then on speed.

## Sources

- [Bald: the world's fastest linker, Kevin Heavey, 4 December 2026](https://heavey.dev/2026/12/04/bald/)
- [Bald GitHub repository (README)](https://github.com/kevinheavey/bald)
- [Bald linker debuts with claims of beating Mold, FOSSWire, 4 December 2026](https://fosswire.org/news/bald-linker-debuts-with-claims-of-beating-mold-on-elf-mach-o)
- [Mold design notes (copy of the repository)](https://github.com/terminus/mold)
