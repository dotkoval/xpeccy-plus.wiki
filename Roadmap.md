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

**A regression check.** All three platforms are built by CI now, every night and off a version
tag, which means a broken build is noticed the same day - but a build that starts and shows
the wrong picture still is not. TSConf was broken for about half a year before anyone noticed.
The fixtures already exist - the 17 profiles and 34 roms in `config/` - so the useful minimum
is: boot each profile, run a fixed number of frames, hash the frame buffer, compare against a
stored golden image. Most of the machinery is there too; what is missing is a mode that runs
N frames and exits. It then runs in every build, on every platform, including the ones nobody
here can sit in front of.

**macOS as a released platform.** The dmg CI builds has been confirmed working on a real
machine, and there is somebody willing to test builds - which was the only thing the platform
was ever waiting on. What is left is distribution rather than code. The bundle carries an
ad-hoc signature, so a dmg downloaded from GitHub arrives quarantined and Gatekeeper treats it
as coming from an unidentified developer; clearing that properly means a paid Apple developer
account and a notarisation step in the build, and until then the download needs instructions
next to it. Builds are arm64 only, and Intel Macs are not planned.

## Debugger

The part of the emulator this fork cares most about.

**Conditional breakpoints.** The oldest standing request. The expression evaluator in
`src/watcher.cpp` already resolves registers, labels and parenthesised sub-expressions, so
this is a condition on a breakpoint plus a call into what exists. The condition will be
stored as plain text and an unknown syntax will mark the breakpoint invalid rather than fail
the load, because the grammar will certainly grow after the first round of feedback.

**Panels that detach and update live.** The panels are already dock widgets and the layout is
already remembered between runs, but floating is switched off in the source. It was disabled
because the styling broke on a floating panel - that is the actual work, not the flag. The
same change is what makes a panel useful while the machine runs rather than only when it is
stopped.

**Named layout presets**, and remembering the debugger window's own size, which is not saved
today.

**Appearance.** Font and address format as settings. Dump cell sizes should follow the font
instead of being fixed, which is why the 8/16 bit dump does not line up at some font sizes.

**The memory map panel should show what it looks like it shows.** It reads as a heat map but
only says which pages are rom and which are ram. Xpeccy+ already collects per-cell read,
write and exec counters, and this is where they belong. The panel does have a real function
that is easy to miss - it switches banks, which is the only way to get the disassembler onto
a page that is not currently mapped in.

**Memory under the registers.** An option to show a couple of bytes at each register's
address, beside the register in single-column mode and under it in two-column mode.

**A waveform for sound output.** The tape input has one; the AY and the beeper have nothing.
Useful to anyone writing music or beeper routines.

## Interface

**Border size should apply when Apply is pressed.** It does not today: the running machine
picks the new size up straight away, but the window is only resized when the settings dialog
is closed, so in between the picture is stretched into a window that no longer fits it. The
two live in different places - the video layout is rebuilt from the dialog's `apply()`, the
window from the handler that runs when the dialog goes away.

**One set of sound chip settings, not three.** Type, clock and stereo mode are asked
separately for each of the three PSGs, which is three times the questions for an answer nobody
varies - a machine has one kind of chip in it, at one clock, wired one way. What does vary is
how many chips there are and what the second one is, and that is already a single choice
further down the same page. Chip settings become one set; anything that really is a different
chip alongside the first, TSFM being the case that matters, belongs in that list of multichip
modes rather than as three free-form slots.

## Playing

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

**Profiles as configurations.** Every profile is instantiated at startup and any change to
the running machine immediately rewrites the profile it came from. There is no notion of a
configuration you can start from a known state. Each profile also restores its own tape and
disk from last time, so changing machine changes what is loaded - which is rarely what you
wanted when you only meant to try the same program somewhere else.

**An SD card served from a folder.** Asked for on TSConf, and it would work the same on every
machine here that has a card slot. Today the card is an image file that has to be built and
mounted somewhere else before anything can be copied into it; the ask is to point the emulator
at a directory and let the machine see a FAT32 card, read-only to begin with. The card layer
is already the right shape for this - everything the machine does reaches the image through
one 512-byte sector read - so the work is generating a volume rather than changing an
interface: boot sector, both copies of the table and the directory entries laid out once when
the folder is mounted, and file data mapped onto clusters from there. Writing is a second
feature, and a much bigger one than reading.

**RZX.** Recording is not supported at all, and images that carry a packed snapshot cannot be
opened.

**Remote control, and an editor talking to the emulator.** There is a small network interface
already. The natural successor to the regression work, since both need the same thing: a way
to drive the emulator without a person in front of it.

**Tape loading.** Auto-detect exists now but leans on how often the port is polled, which
misreads a program sitting in a key-waiting loop. Faster loading of `.tzx` is a separate gap.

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
