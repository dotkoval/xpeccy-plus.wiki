What Xpeccy+ is working on, roughly in the order it is likely to happen. Priorities, not
promises: anything here can move, and the further down an item sits, the less has been
decided about it.

The focus is the experience of using the emulator - for development and for playing - on
ZX Spectrum compatible machines.

## How releases work

A release ships when one thing is finished, not when a set of things is. Versions are
`YEAR.NUMBER`, so cutting one costs nothing and finished work never waits for company.

## Next

**Presets instead of profiles.** A profile today is the machine *and* your settings in one
file, it is rewritten the moment you change anything on the running machine, and updating
Xpeccy+ overwrites what you had. The plan: machine presets ship with the emulator and stay
untouched; a profile holds your own choices on top of one - "Default", "Gaming",
"Development". Updating then means replacing the presets instead of merging into them.

**Speed control and rewind.** Slow motion, a fast-forward multiplier, frame by frame, and a
ring buffer of save states to step back through - on hotkeys, with a small control bar rather
than the whole debugger window. The hard part is a snapshot that captures everything, mounted
images included. Fast mode needs its own look as well: skipping the per-dot work would make it
several times quicker than it is.

**Fewer machines.** Support for platforms outside the ZX line gets switched off rather than
deleted, while upstream fixes are still worth taking. It also removes a class of cosmetic
problems - address fields sized for 32-bit addresses no ZX machine has - and shortens the list
of debugger panels that have nothing to show.

**A regression check.** CI builds all three platforms nightly, so a broken build is caught the
same day; a build that starts and shows the wrong picture is not - TSConf was broken for about
half a year before anyone noticed. Boot each bundled profile, run a fixed number of frames,
hash the frame buffer, compare against a stored image. The missing piece is a mode that runs N
frames and exits, which the debugger wants anyway.

## Debugger

The part of the emulator this fork cares most about.

**Run for N frames.** Stepping stops at an instruction; nothing says "run fifty frames and
stop". It is the natural granularity for anything that draws, it is what the regression check
above is missing, and it is one of the first things a breakpoint condition should be able to
count.

**Ports as input.** Deciding from the debugger what a read of the keyboard or a joystick port
returns, and holding it until it is changed - so an input routine can be tested with nobody at
the keyboard.

**Panels that float.** They are already dock widgets with a remembered layout, but floating is
switched off in the source because the styling broke on a floating panel. That is the work. It
is also what makes a panel useful beside the emulator while the machine runs - the heat map in
particular, which wants a second layer showing only the current frame over the accumulated one.

**Panels that match the machine.** The AY panel shows three chips whether the machine has
three, one or none. The list of panels should follow the loaded machine.

**A frame-budget view.** Right now the border is the profiler: you colour it and count
stripes. The idea taking shape in the ZX coding chat is to record what the border did, or what
was written to a debug port, and show it per frame as a strip beside the screen with some
history - so a frame that runs over budget is visible without recording video and stepping
through it. Nothing is settled, including whether the markers come from the Spectrum side or
from breakpoints on labels.

**Logging to a file.** Breakpoint hits and events as they happen, written out for something
else to read. Asked for by TmK.

**Small things people keep hitting.** A breakpoint gutter in the listing instead of colouring
the whole row; splitters you can actually grab; the pixel readout as its own indicator with
the character cell and the T-state rather than a line of text; a key to switch the video page
between 5 and 7; reloading the last snapshot and its labels together with one key (Alexander
Kolnogorov); the memory dump losing its selection.

**A waveform for sound output.** The tape input has one; the AY and the beeper have nothing.
Useful to anyone writing music or beeper routines.

## Interface

**A menu in the emulator window.** Everything is on the right mouse button today, which nobody
finds. This is the one thing standing between the emulator and people outside the local scene,
who will not be told where to click.

**The fullscreen menu.** That right-button menu does not appear in fullscreen on Windows. The
cause is known - exclusive flip presentation - the fix is not.

**Settings where you expect them.** The options pages have grown by addition and it shows,
worst on the hotkey page: one flat list, most of the width empty. Group it by where the key
works, and keep regrouping the rest as needs turn up.

**Shortcuts that fit the platform.** macOS now has Cmd+, and Cmd+Q; what is still missing is a
base set chosen for that keyboard instead of borrowed from Windows.

**A hint bar.** The important keys along the bottom of the window, the way Norton Commander and
the ZX Next menu do it. Asked for by Sergei Smirnov, and it answers the discoverability
problem better than a manual does.

**Opening archives.** A `.zip`, `.rar` or `.7z` with images inside, opened directly - the one
image if there is one, a short list if there are several.

**Screenshots that catch what was meant.** Synchronised to the start of a frame, the active
screen page on a 128K machine, gigascreen.

## Picture and sound

**Shaders worth having.** Multi-pass, parameters exposed in the interface, and access to the
previous frame - which is what phosphor persistence and flicker blending actually need. The
aim is one good CRT shader with knobs, not ten shaders each hard-coding a setting. RetroArch's
shader format was looked at and is too much to carry. Compile errors should reach a log too.
Volutar is working on the shader itself.

**Sound as a subsystem.** Latency now looks after itself, which was the loudest symptom. What
is left is structural: sound wants its own thread and a synchronisation model that does not
depend on how the audio buffer happens to be filled. One visible bug rides along - a chip's
period is kept in whole nanoseconds, so an AY asked for 1.773447 MHz runs about 0.3% fast.

**The beeper.** Digital sound comes out crunchier than it should: the decimation filter is too
weak, and a real Spectrum's speaker rolls off above about 3 kHz on top of that. Volutar has
been measuring both.

**Input lag.** Measured on the picture: level with Spectaculator, and only MAME is faster.
Sound lag has never been measured, and ideally the two match.

## Playing

**Gamepads identified properly.** Devices are keyed by name, which is why a pad is not always
recognised again after replugging.

**Input read more than once a frame.** The keyboard and the pads are polled once per frame, at
the end of it. Polling several times a frame takes a few milliseconds off the input lag.

## Automation

All of it wants the same thing: driving the emulator with nobody in front of it.

**More of the emulator on the command line.** A fair amount is there - a config directory, a
binary at an address, labels, a fetch breakpoint, the starting PC and SP. Missing is
everything that lets a script decide what happened: run N frames and exit, write out the
screen, memory or registers, and say through an exit code whether a breakpoint was hit.

**A trace between breakpoints.** Start, and from the first time a breakpoint is hit until the
next one, write what the processor did to a file. Cheap once the above exists, and it turns
"why is this frame different" into a diff.

**Remote control.** There is a small network interface already. Speaking to DeZog is one
candidate for what it would talk to, not a commitment.

## Documentation

Getting started and a debugger guide, in English, travelling with the release rather than
living somewhere else. Written after the debugger layout settles - screenshots taken before a
rework have to be taken again.

The bigger half of it belongs in the program: tooltips, a "?" that explains the thing you
point at, help next to the features that need it. Clicking a register in the debugger
navigates to that address, and almost nobody knows.

## Further out

**RZX.** Recording is not supported at all, and images that carry a packed snapshot cannot be
opened.

**Tape loading.** Auto-detect leans on how often the port is polled, which misreads a program
sitting in a key-waiting loop. Custom loaders are a separate gap: a `.tzx` carrying its own
loader is played at tape speed, with none of the shortcuts the standard blocks get.

**Recording video.** Sound can already be saved to a wav file while the machine runs; the
picture cannot, and people capture the window instead. Asked about now and then.

**Timing on the rarer machines.** The 48K, 128K, +2 and +2A/+3 are done and tested against
real hardware. Scorpion, the ATMs and the rest have almost no precise timing tests to check
against, so they may still be off.

**Drive sound.** A floppy that sounds like one. Pure atmosphere - MAME shows it can be done,
and that it can be done better than MAME does it.

## Asked about often

Not refusals - just an honest account of what each one costs.

**ZX Next.** The most frequent request by a distance, and closer to a second machine than a
feature: 28 MHz and its speed modes, the copper, extra video modes, sprites, DMA, its own
banking and esxDOS. It also has to run fast, which the current per-dot rendering would not.
MAME is the best option for it today.

**TSFM, ZXM-Moonsound and other later sound hardware.** TSFM is the smaller of the two -
upstream has a YM2203 core that Xpeccy+ inherits. Moonsound needs an OPL4 and its sample rom.
Both wait for someone who uses them to ask.

## Contributing

Issues and pull requests are welcome, including "this profile is wrong" - single-handed
projects miss things, and machine settings are where they get missed most.
