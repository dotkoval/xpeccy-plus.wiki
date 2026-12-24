What Xpeccy+ is working on, roughly in the order it is likely to happen. Priorities, not
promises: anything here can move, and the further down an item sits, the less has been
decided about it.

The focus is the experience of using the emulator - for development and for playing - on
ZX Spectrum compatible machines.

Most of the order below serves one goal: telling people outside this project that it exists.
The menu, the manual, the update notice, the CRT looks and netplay are in; what is left on that
road is the Debugger's own window and the files you open. Everything that makes a stranger's
first hour go well is still ranked above everything only the author would notice.

## How releases work

Versions are `YEAR.NUMBER`: the year, then the release's number within it, so 2027.1 follows
2026.12. A third number, as in 2026.12.1, is a release of fixes that should not wait for the
next one. A release comes out when enough is finished to be worth an update - lately every few
weeks - and finished work does not wait for a date. What each one brought is in
[CHANGELOG.md](https://github.com/dotkoval/xpeccy-plus/blob/main/CHANGELOG.md).

Between releases, every night that something has changed, the newest code is built for every
system and published as a pre-release, the Development build. Help > Check for Updates offers
it on the Development channel. It carries what has been finished since the last release, and
it may be unstable.

## Next

**Text over the picture.** The messages and signs drawn over the picture get one design. The
letters gain Cyrillic for Russian and Ukrainian, in the same style as the Latin ones and sharp
at every size. Messages that come one after another stack up and leave by themselves, and a key
drops down a console with every message of the run, to scroll back through. The signs at the
left of the picture - keyboard, joystick, mouse, tape, disk - become larger and are drawn alike,
as the snowflake and the speed signs already are. Later the console takes commands and
settings, once the names the command line, the control port, the settings file and the hotkeys
use are brought to one set.

**Disks and tapes saved as you go.** An option to write what a program saves on a disk or a
tape into its image file by itself, soon after the write, so that a crash or a power cut loses
nothing. A save is written so that the file is always whole: the old image or the new one,
never part of each.

**The Debugger's own menu and toolbar.** The Debugger has grown a long list of commands that
live only on keys and right clicks. It gets what the main window got: a menu bar with every
command and its key, a toolbar for the whole window with the run and step buttons, and table
headers that can be resized and hidden. The memory dump's right-click menu learns to mark a
block as bytes, words, text or code, and a breakpoint gets a mark beside its row, not just a
color.

**An Open dialog of our own.** A folder of tens of thousands of files already lists in
seconds. What the system dialog cannot give is a quick search as you type, a preview of the
image under the pointer and a zip opened as a folder.

## Input, tapes and disks

**The Recreated ZX Spectrum keyboard.** In its Game layer each key's press and its release
come as two different characters. Decoded, the keyboard becomes the Spectrum's own on every
machine, whatever the host's layout.

**A tape deck's tone controls.** A WAV played as a tape gets a low cut and a high cut before
the comparator, as a deck's knobs did - a sampler's voice can hide behind hum and hiss. Off by
default, so nothing that loads now changes.

**A TR-DOS disk with no boot file.** RUN on its own looks for a file named boot. When a disk
has none, the emulator is to step in at the moment TR-DOS finds nothing, with the kind of boot
picked in Options: a boot file that TR-DOS loads as if the disk had it, or a file menu drawn in
the machine's own style. The image is left as it is.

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

**Panels that float.** The screen, the sound chips, the heat map and the ZX Evolution and Next
panels already detach into windows of their own; the rest are docks. The heat map also gets a
darker look, and perhaps a layer that lights up what the program touches right now over what
it has touched so far.

**Graphics at hand.** The Memory Sprite Scanner, which looks through memory for pictures, is to
open without the Debugger, as a panel or a window of its own like the Screen. The Screen panel
gets a magnifier under the pointer.

**A frame-budget view.** Spans between two breakpoints already measure the time from one to
the other in T. The idea is to see the budget on the screen: record what the border did, or
what was written to a debug port, and show it per frame as a strip beside the picture with some
history - so a frame that runs over is visible without recording video and stepping through it.
Beside it, figures for the curious about the program running, such as how many times a second
it reads its controls.

**Watches in the log.** A logging breakpoint writes a line on every hit, with the registers and
the pages or the values asked for; a watch that changes cannot yet.

## Picture

**Black frame insertion.** On a display running at 100 Hz or more, or one with variable
refresh, a black frame between the pictures gives back the motion clarity of a CRT: black,
faded or rolling, with a guard for LCDs that do not like it. Variable refresh in fullscreen
first, a fixed 100 Hz after. It is measured with a 240 fps camera before it is built.

**Shaders from elsewhere.** The shader engine reads the names slang shaders use, so a preset
from that world can be brought across. A command-line tool will turn a `.slangp` or `.glslp`
into a preset of ours, with the heavy compiler on the importing machine only, never in the
emulator.

**Only the picture for streaming.** Borderless Window already gives OBS the picture alone. The
aim is the same from the ordinary window, with its menu and bars: on Windows the picture gets a
window surface of its own, which a game capture can take by itself. Whether it can is tried in
a small test program first.

## Automation

**More of the emulator on the command line.** `--bench` runs a program with no window, ends on
a breakpoint, says by its exit code how it went, and can write out the last picture, a snapshot
and the breakpoints' log. Missing is a trace of every instruction from one breakpoint to the
next, which turns "why is this frame different" into a diff.

**A runner for tools.** People ask for an MCP server, so an assistant can drive the emulator.
The way chosen will keep the windowed emulator untouched: a headless runner, or the command
line and control port grown.

## Platforms

**Opening files from the system.** A window where you tick the formats that should open with
Xpeccy+ on a double click: on Windows for your user alone, with no installer and no
administrator rights. macOS and Linux each allow a program less here, and get what they allow.

**Linux on Qt 6.** The AppImage is on Qt 5 for the oldest systems it has to start on. What a
move costs - the glibc floor, the runtime, updating from the Qt 5 AppImage - is to be worked
out, with Flatpak looked at beside it.

**The ZX Spectrum Next core 3.03.** System/Next 26.11 brings the Blitter (zxnDMA) to every
Next. It waits for the core's sources to be published.

## Further out

**Timing on the rarer machines.** The 48K, 128K, +2 and +2A/+3 are tested against real
hardware. The two Scorpion boards, the Profi v3 and the ZXM-Phoenix follow their schematics,
and ZX Evo follows its FPGA sources. ATM Turbo 2+ and the Profi v5 have nothing precise to
check against yet, so they may still be off.

**Shadow RAM on any board.** Many clones had RAM under the ROM, switched in by a port of their
own. The Robik can have it already; the same choice is to come to the other machines, with the
ways other clones switched it.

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
