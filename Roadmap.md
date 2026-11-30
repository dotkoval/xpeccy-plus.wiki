What Xpeccy+ is working on, roughly in the order it is likely to happen. Priorities, not
promises: anything here can move, and the further down an item sits, the less has been
decided about it.

The focus is the experience of using the emulator - for development and for playing - on
ZX Spectrum compatible machines.

Most of the order below serves one goal: telling people outside this project that it exists.
The menu, the manual, the update notice and the CRT looks are in; what is left on that road is
the Debugger's own window and the files you open. Everything that makes a stranger's first
hour go well is still ranked above everything only the author would notice.

## How releases work

A release ships when one thing is finished, not when a set of things is. Versions are
`YEAR.NUMBER`, so cutting one costs nothing and finished work never waits for company. What
each one brought is in [CHANGELOG.md](https://github.com/dotkoval/xpeccy-plus/blob/main/CHANGELOG.md).

## Next

**The Debugger's own menu and toolbar.** The Debugger has grown a long list of commands that
live only on keys and right clicks. It gets what the main window got: a menu bar with every
command and its key, a toolbar with the run and step buttons, table headers that can be
resized and hidden, and a click in the breakpoint list that takes the listing there. A
breakpoint gets a mark beside its row, not just a color.

**Black frame insertion.** On a display running at 100 Hz or more, or one with variable
refresh, a black frame between the pictures gives back the motion clarity of a CRT: black,
faded or rolling, with a guard for LCDs that do not like it. Variable refresh in fullscreen
first, a fixed 100 Hz after. It is measured with a 240 fps camera before it is built.

**Shaders from elsewhere.** The shader engine reads the names slang shaders use, so a preset
from that world can be brought across. A command-line tool will turn a `.slangp` or `.glslp`
into a preset of ours, with the heavy compiler on the importing machine only, never in the
emulator.

**Fewer paints at fast forward.** At x4 to x16 nothing is gained by drawing more pictures than
the display shows. Measured first: it may already be so.

**PZX tapes** read as they are written - pulses, data, pauses and stops - with the loading
flash on the standard data blocks.

**HFE disk images** (HxC, FlashFloppy) read and written in every drive, tracks as recorded, so
a disk from a floppy emulator comes back as it went.

**An Open dialog of our own.** A folder of tens of thousands of files already lists in
seconds. What the system dialog cannot give is a quick search as you type, a preview of the
image under the pointer and a zip opened as a folder.

## Input and tapes

**The Recreated ZX Spectrum keyboard.** In its Game layer each key's press and its release
come as two different characters. Decoded, the keyboard becomes the Spectrum's own on every
machine, whatever the host's layout.

**A tape deck's tone controls.** A WAV played as a tape gets a low cut and a high cut before
the comparator, as a deck's knobs did - a sampler's voice can hide behind hum and hiss. Off by
default, so nothing that loads now changes.

**Pads read off events rather than a timer.** They are on a thread of their own now; reading
them as SDL reports them would drop the last millisecond of polling.

## Debugger

The part of the emulator this fork cares most about.

**Frame by frame.** Stepping the machine one frame at a time while it is paused, on a hotkey,
with a small control bar rather than the whole Debugger window; and "run fifty frames and
stop", the natural granularity for anything that draws.

**Ports as input.** Deciding from the Debugger what a read of the keyboard or a joystick port
returns, and holding it until it is changed - so an input routine can be tested with nobody at
the keyboard.

**Panels that float and match the machine.** The screen and the sound chips already detach
into windows of their own; the rest are docks. The heat map wants it most - with a second
layer showing only the current frame over the accumulated one, and a darker look. And a disk
panel has no business on a machine with no drive.

**A frame-budget view.** Right now the border is the profiler: you color it and count
stripes. The idea is to record what the border did, or what was written to a debug port, and
show it per frame as a strip beside the screen with some history - so a frame that runs over
budget is visible without recording video and stepping through it.

**Watches in the log.** A breakpoint can put a line in the event log on every hit, with the
registers and the pages; a watch that changes cannot yet.

## Automation

**More of the emulator on the command line.** `--bench` runs a program with no window, ends
on a breakpoint and says by its exit code how it went. Missing is writing out the screen,
memory or registers at the end, and a trace from one breakpoint to the next, which turns "why
is this frame different" into a diff.

**A runner for tools.** People ask for an MCP server, so an assistant can drive the emulator.
The way chosen will keep the windowed emulator untouched: a headless runner, or the command
line and control port grown.

## Platforms

**Linux on Qt 6.** The AppImage is on Qt 5 for the oldest systems it has to start on. What a
move costs - the glibc floor, the runtime, updating from the Qt 5 AppImage - is to be worked
out, with Flatpak looked at beside it.

**The ZX Spectrum Next core 3.03.** System/Next 26.11 brings the Blitter (zxnDMA) to every
Next. It waits for the core's sources to be published.

## Further out

**Drive sound.** A floppy that sounds like one: the motor, the head stepping and loading, the
knock at track zero. Pure atmosphere, kept quiet under fast disk access, fast forward and
rewind.

**Netplay.** Joining a running machine over the internet, both players behind home routers
with no port forwarding, and a mode to show a program to someone and point at it. Being
researched: rollback or lockstep, what it costs in input lag, and how much of the emulator is
already deterministic enough.

**Timing on the rarer machines.** The 48K, 128K, +2 and +2A/+3 are tested against real
hardware. The two Scorpion boards, the Profi v3 and the ZXM-Phoenix follow their schematics,
and ZX Evo follows its FPGA sources. ATM Turbo 2+ and the Profi v5 have nothing precise to
check against yet, so they may still be off.

## Asked about often

Not refusals - just an honest account of what each one costs.

**ZXM-Moonsound and other later sound hardware.** An OPL4 is an OPL3 with a 24 voice sampler
bolted on, the samples live in a two megabyte ROM nobody can ship, and the card itself was
built in tiny numbers. It waits for someone who uses one to ask.

**Interface 1, +D, Multiface, Opus.** A long list of classic peripherals, each a machine of its
own to get right. divMMC came first because it is still sold and still how people move files
onto a real Spectrum; the rest wait for someone who uses one.

## Contributing

Issues and pull requests are welcome, including "this machine is wrong" - single-handed
projects miss things, and machine settings are where they get missed most.
