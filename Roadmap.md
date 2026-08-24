What Xpeccy+ is working on, roughly in the order it is likely to happen. This is a list of
priorities, not a list of promises: anything here can move, and the further down an item
sits the less has been decided about it.

The focus is the experience of using the emulator - for development and for playing - on
ZX Spectrum compatible machines. Emulation accuracy is not what this fork competes on.

## How releases work

A release ships when one thing is finished, not when a set of things is. Versions are
`YEAR.NUMBER`, where `NUMBER` is a plain counter, so cutting a release costs nothing and
there is no reason to hold finished work back waiting for company.

## Next

The release being put together now is built around conditional breakpoints, with a handful
of small fixes and small requests riding along with them.

**Conditional breakpoints.** The oldest standing request, and the shape to copy is Unreal's:
a condition written as a C-like expression and checked when the breakpoint is reached, so one
entry can say "anywhere in this range", "any write of this value to this port", or "when the
instruction about to run is this one". That asks for more than registers and labels. The
expression needs the port an `in` or an `out` used and the value that went with it, the
address and the data of a memory access, and memory read through an expression, which is what
turns a breakpoint into "stop when that page is switched in" or "stop when this byte changes".
The evaluator behind the watcher already resolves registers, labels and parenthesised
sub-expressions, and is where this grows from. Conditions are kept as plain text, and one that
no longer parses marks its breakpoint invalid instead of failing the load, because the grammar
will certainly grow after the first round of feedback.

**A regression check.** All three platforms are built by CI now, every night and off a version
tag, which means a broken build is noticed the same day - but a build that starts and shows
the wrong picture still is not. TSConf was broken for about half a year before anyone noticed.
The fixtures already exist - the 17 profiles and 34 roms in `config/` - so the useful minimum
is: boot each profile, run a fixed number of frames, hash the frame buffer, compare against a
stored golden image. Most of the machinery is there too; what is missing is a mode that runs
N frames and exits, which is the same counter the debugger wants anyway (see below). It then
runs in every build, on every platform, including the ones nobody here can sit in front of.

**macOS as a released platform.** The dmg CI builds has been confirmed working on a real
machine, and there is somebody willing to test builds - which was the only thing the platform
was ever waiting on. What is left is distribution rather than code. The bundle carries an
ad-hoc signature, so a dmg downloaded from GitHub arrives quarantined and Gatekeeper treats it
as coming from an unidentified developer; clearing that properly means a paid Apple developer
account and a notarisation step in the build, and until then the download needs instructions
next to it. Builds are arm64 only, and Intel Macs are not planned.

## Debugger

The part of the emulator this fork cares most about.

**Running on for a number of frames.** Stepping stops at an instruction; there is nothing that
says "let it run fifty frames and stop there". It is the natural granularity for anything that
draws, and it opens two more doors at once: driven from the command line rather than from the
debugger it is the piece the regression check above is missing, and as a condition it is one
of the first things a conditional breakpoint should be able to count.

**Ports as input.** Deciding from the debugger what a read of the keyboard or a joystick port
returns, and holding it until it is changed. It makes an input routine testable without
somebody sitting at the keyboard, and it is the local half of the same idea as driving the
emulator from outside.

**Panels that detach and update live.** The panels are already dock widgets and the layout is
already remembered between runs, but floating is switched off in the source. It was disabled
because the styling broke on a floating panel - that is the actual work, not the flag. The
same change is what makes a panel useful while the machine runs rather than only when it is
stopped.

**Appearance and layout.** Fonts and formats where they are still fixed, grouping where it
has stopped making sense. None of this is one change - it is the ordinary upkeep of an
interface people spend hours inside, adjusted as it gets used and as expectations move.

**More out of the memory map panel.** It reads as a heat map but only says which pages are rom
and which are ram, and its one real function is easy to miss entirely: it switches banks,
which is the only way to get the disassembler onto a page that is not currently mapped in.
Xpeccy+ already collects per-cell read, write and exec counters, and this is the panel they
belong in.

**A waveform for sound output.** The tape input has one; the AY and the beeper have nothing.
Useful to anyone writing music or beeper routines.

## Interface

**Settings where you expect them.** The options windows have grown by addition, and the
grouping shows it. Expect the panels to be regrouped and redesigned as needs turn up, rather
than the present arrangement being treated as fixed.

**Shortcuts that fit the platform.** Every key binding today has one default, carried over
from Windows, on every platform - down to expecting a Pause key that a Mac keyboard does not
have. The first person testing on macOS asked for the obvious things: opening settings on
Cmd+, the way every native app does, and a base set of bindings chosen for that keyboard
rather than borrowed from another one.

**Overscan.** The border setting stops at the edge of what the machine's layout calls the
visible area; the blanking and retrace parts of the frame are not drawn at all. Demos that put
graphics out there have nowhere to show them, and an option to keep the whole frame is what
they need.

**Screenshots that catch what was meant.** Taking a shot should follow what people actually
want out of it: synchronised to the start of a frame, the active screen page on a 128K
machine, gigascreen, and so on.

## Gaming

**Speed control.** Slow motion and a fast-forward multiplier on hotkeys. Fast mode today is
only on or off.

**Gamepads identified properly.** Devices are keyed by name, which is why a pad is not always
recognised again after replugging.

**Rewind.** A ring buffer of save states. It depends on snapshots being complete and fast on
every profile, which is a correctness risk that cannot be judged by eye, so it waits for the
regression check above.

## Documentation

Getting started and a debugger guide, in English. Xpeccy has had good documentation written
for it before, and it should travel with the distribution instead of living somewhere else.
There is a real discoverability problem to solve: clicking a register in the debugger
navigates to that address, and almost nobody knows.

Written after the debugger layout settles - screenshots taken before a rework have to be
taken again.

## Further out

Wanted, thought about, not scheduled.

**Profiles become presets.** Every profile is instantiated at startup and any change to the
running machine rewrites the profile it came from, so there is no known state to return to and
nothing stops a configuration being overwritten by accident. The direction is a set of machine
presets that ship with the emulator, kept apart from whatever you change yourself - which also
makes updating Xpeccy+ a matter of replacing the presets instead of merging into them.

**An SD card served from a folder.** Asked for on TSConf, and it would work the same on every
machine here that has a card slot. Today the card is an image file that has to be built and
mounted somewhere else before anything can be copied into it; the ask is to point the emulator
at a directory and let the machine see a FAT32 card, read-only to begin with. The card layer
is already the right shape for this - everything the machine does reaches the image through
one 512-byte sector read - so the work is generating a volume rather than changing an
interface: boot sector, both copies of the table and the directory entries laid out once when
the folder is mounted, and file data mapped onto clusters from there. Writing is a second
feature, and a much bigger one than reading.

**Timing on the 48K.** Where the interrupt sits in the frame and how much of it is visible
have been measured against a real machine and against other emulators, and correcting them is
a change of settings rather than of code. Contention is the part that is not: a block copy
through contended memory costs about half of what it should, because only the two memory
accesses of an instruction are charged for and not the cycles the processor spends holding an
address on the bus, and reads from a port are not contended at all. Getting that right means
per-instruction timing patterns in the processor core, which is deliberately not being opened
up yet.

**Sound as a subsystem.** One symptom is visible today: a chip's period is kept in whole
nanoseconds, so an AY asked for 1.773447 MHz runs about 0.3% fast. Rather than patching that
alone, sound wants a pass of its own - its own thread, a synchronisation model that does not
depend on how the audio buffer happens to be filled, and possibly an outside AY implementation
in place of the built-in one. None of that is decided; it is where the thinking is going.

**RZX.** Recording is not supported at all, and images that carry a packed snapshot cannot be
opened.

**More of the emulator reachable from the command line.** A fair amount is there already - a
profile's config directory, a binary at an address, a labels file, a fetch breakpoint, the
starting PC and SP. What is missing is everything that lets a script decide what happened:
running a set number of frames and exiting, writing out the screen, memory or registers, and
saying through an exit code whether a breakpoint was hit. That turns the emulator into
something a build can call, which is what automating development and debugging asks for, and
it is the same groundwork the regression check needs.

**Remote control, and an IDE talking to the emulator.** There is a small network interface
already. The natural successor to the regression work, since both need the same thing: a way
to drive the emulator without a person in front of it. Speaking to DeZog is one candidate for
what it would talk to, not a commitment.

**Tape loading.** Auto-detect exists now but leans on how often the port is polled, which
misreads a program sitting in a key-waiting loop. Custom loaders are a separate gap: a `.tzx`
that carries its own loader is played at tape speed, with none of the shortcuts the standard
blocks get.

**Recording video.** Sound can already be saved to a wav file while the machine runs; the
picture cannot. Asked about now and then, nothing decided.

**Fewer machines, better ones.** Support for platforms outside the ZX line will be switched
off rather than deleted, at least while upstream fixes are still worth taking. Several
cosmetic problems come from the same place - address fields are sized for 32-bit addresses
that no ZX machine has.

## Asked about often

Not refusals - just an honest account of what each one costs, so nobody has to guess.

**ZX Next.** The most frequent request by a distance. It is closer to a second machine than a
feature: processor speed modes, additional video modes, sprites, DMA, its own banking scheme
and esxDOS. Nothing about it is impossible here, and nothing about it is small.

**TSFM, ZXM-Moonsound and other later sound hardware.** TSFM is much the smaller of the two -
upstream already has a YM2203 core that Xpeccy+ inherits. Moonsound needs an OPL4 and its
sample rom. Both wait for someone who actually uses them to ask.

## Contributing

Issues and pull requests are welcome, including "this profile is wrong" - single-handed
projects miss things, and machine settings are where they get missed most.
