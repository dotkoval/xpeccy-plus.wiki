Xpeccy+ follows [Xpeccy](https://github.com/samstyle/Xpeccy) by SAM style as a one-way feed:
upstream builds are merged in, nothing goes back the other way. Most of a merge is
uneventful and needs no record beyond the commit itself. This page is for the rest - the
upstream changes that were looked at and deliberately left out, and the places where this
fork keeps an answer of its own. A merge commit cannot say "I took this file but not that
idea", and without a note somewhere the same argument gets re-fought at the next merge.

Everything on this page is ZX Evo (TSConf) so far. That is not a coincidence: it is the part
both this fork and upstream have been working on at the same time.

**Resolved through build `20260824`.** In a checkout with an `upstream` remote,
`git log main..upstream/master` lists the builds still waiting for a decision, and stays
true without anyone maintaining it. A build that was looked at and left out is recorded
with an empty `git merge -s ours <sha>` - it changes no files, it only keeps that list
honest. The reason a build was left out lives here, not in the merge.

Taking a skipped change later is a file-level job, not a merge: a merge would only bring
what upstream has added on top of it. Diff the file against `upstream/master` and take it
whole.

## Looked at, not merged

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
