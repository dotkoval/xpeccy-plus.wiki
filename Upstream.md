Xpeccy+ follows [Xpeccy](https://github.com/samstyle/Xpeccy) by SAM style as a one-way feed:
useful upstream work is taken from it, nothing goes back - upstream has pull requests
disabled. Since 30 August 2026 this is not a GitHub fork either: the repository was detached
from the fork network. Nothing about the feed changes, because the git side never depended on
that label - `upstream` is a remote like any other, and the commands below are the same ones.

Most of what gets taken is uneventful and needs no record beyond the commit itself. This page
is for the rest - the upstream changes that were looked at and deliberately left out, and the
places where this fork keeps an answer of its own. A commit cannot say "I took this file but
not that idea", and without a note somewhere the same argument gets re-fought at the next
build.

Everything on this page is ZX Evo (TSConf) so far. That is not a coincidence: it is the part
both this fork and upstream have been working on at the same time.

## How a build is handled

Take what is wanted with `git cherry-pick` - it keeps the author, and it keeps the choice at
the level of a single change instead of a whole build. Then mark the build as dealt with:

    git merge -s ours <sha>

That merge changes no files. Its only job is to make `git log main..upstream/master` list the
builds still waiting for a decision, which a cherry-pick alone cannot do - it copies the
content but leaves the build looking untouched forever. One mark closes everything before it,
so a round of triage ends with a single `-s ours` on the newest build handled, whatever was
taken and whatever was refused. Merging a build for its content is not the route any more.

**Resolved through build `20260824`.** The reason a build was left out lives on this page, not
in the merge that marks it.

One consequence worth knowing: `-s ours` moves the merge base, so taking a skipped change
later is a file-level job. A merge at that point would bring only what upstream has added on
top of it. Diff the file against `upstream/master` and take it whole.

## Looked at, not taken

**Build `20260818` - the NOGFX and NOTSU bits of `#00AF`.** Skips the bitmap and text layer
for the whole line when the picture is switched off, and adds the previously unimplemented
bit that turns tiles and sprites off. Prepared and built here, not merged. Both bits are
already handled where the picture is drawn in this fork, so what actually changes is text
mode under NOGFX and NOTSU itself, and nothing tested here exercises either. It is waiting
for a reason to go in, not for a fix. The one thing worth checking before it does: the bit
that is said to be NOTSU is upstream's reading of the hardware, and the TSConf documentation
does not describe it.

**Build `20260819` - the line rendered in the horizontal blanking.** Moves the whole-line
pre-render from the start of the line into the blanking, so that a line is prepared one line
ahead the way the video controller does it, and rewrites the frame interrupt position to
match. Tried and rejected: sprites come out shifted and the top line of the picture fills
with rubbish. The same shows on upstream's own build, so it is not something the merge
introduced. The reasoning behind it is sound and may come back later - the interrupt position
really is counted from the leading edge of the blanking, which the tsconf firmware confirms -
but the change as it stands costs more than it fixes.

## Kept different on purpose

**Where the frame interrupt fires.** Upstream adds the cost of rendering the line to the
position, which drags the interrupt around with whatever is on screen and, on a heavy line,
puts it past the end of the line, where it is never reached at all. That is a freeze, and it
was one, in a demo, reproducibly. Here the position comes from the register alone.

**Colour 0 in text mode.** Upstream shows the border wherever a text pixel has colour 0.
Only the tile and sprite layer is transparent; in the text layer colour 0 is a colour like
any other, which is also what unreal does.

**Palette writes take effect at the start of the next line** rather than in the middle of the
line being drawn. This one is a deviation from the hardware and is written down as such:
unreal applies such a write at once. Applying it mid-line here leaves single dots of the
wrong colour, because the write lands a dot or two away from where the hardware would have
put it, so the line boundary is the lesser of the two errors until the timing is exact.
