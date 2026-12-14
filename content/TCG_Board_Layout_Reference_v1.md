# The Crazy Game — Board Layout Reference (v2)

**Status: Updated for the Crazy River redesign, and again for the December changes** (Swap space moved to 3 spaces before the Junction; Crazy River's sixth space is now a Life Preserver space, its 13th space is now a (−1) space, and a fourth Crazy Coin space was added after the second (−1) space; the last space before the Castle is now the Dark Vortex). **Earlier status:** Updated for the Crazy River redesign. The Mud Pond Loop, Crazy Beach Loop, Bridge, Sharky Shores, and all Smiley/Frowny/Portal/Escape Box positions outside the Crazy River area are unchanged and remain cross-validated against the Master Rules Reference. Segments 5, 6a, and 6b below have been rebuilt to reflect the new Crazy River Junction, the one-way Crazy River path, and its Crazy Coin Spaces — see the Master Rules Reference, Section 13, and changelog item #52, for the full mechanical rundown.

**Legend:** B = Blank · S = Star · LP = Life Preserver · M = Mud · (−1) = Lose LP space · CC = Crazy Coin space · Smiley/Frowny numbers reflect board order of their *origin* (send) space, independently numbered per type.

---

## Full Path, Start to Castle

### Segment 1 — Start to Mud Pond Loop junction
Start → B, B, B, B, S, **Smiley 1 (send)**, B, LP, B, B, M → **[Junction: Star]**

### Segment 2 — Mud Pond Loop (Section 4)
**Right branch:** B, B, M, **Frowny 1 (entry)**, B, S, B, M, B, LP *(convergence)*
**Left branch:** B, B, B, B, B **[Frowny 5 entry]**, M, S, B, B, B, LP *(convergence — same space as right branch)*

### Segment 3 — Mud Pond convergence to Crazy Beach Loop junction
**Smiley 2 (send)**, B, *(pass under the Bridge here — not a counted space, see Section 6)*, S, M, B **[Frowny 3 entry]**, B, **[2 OR 3 escape box]**, **Smiley 3 (send)**, B, S → **[Junction: Blank]**

### Segment 4 — Crazy Beach Loop (Section 5) — matches existing documentation exactly
**Right/Lower branch:** B, S, B, S *(+ Lower Crazy Beach entry point)*, B, S, B, LP, **Checkered Portal #1** *(only triggers if landed on exactly — see note below)*
**Left/Upper branch:** B, B, S, B, S *(+ Upper Crazy Beach entry point)*, LP, B, **Smiley 4 (send)**, B, B, **Checkered Portal #1** *(same space, same caveat)*

**Important: this Portal is not a mandatory checkpoint.** Both branches' independent numbering ends at this same space, but like any other space, the Portal only triggers if a roll lands a player exactly on it (Section 11). Most rolls will overshoot it — those players simply continue straight into Segment 5 below, on the single already-merged path, without ever teleporting. Only a player who lands exactly on this space gets sent immediately to Checkered Portal #2 (Segment 7).

### Segment 5 — Continuing past Checkered Portal #1's space (for players who don't land exactly on it) to the Crazy River Junction
M, B, B, S, B *(shared space: **Smiley 4 entry** + **Frowny 2 entry**)*, LP, **[Swap space]**, B, B → **[Crazy River Junction]**  *(the Swap space sits 3 spaces before the Junction)*

**The Crazy River Junction is not a fork.** Every player passes through or lands on it, and routing is fully automatic based on Life Preserver count — no player choice, no roll requirement. It's also a standard Life Preserver space: landing exactly on it grants a Life Preserver first, before routing is applied. See Master Rules Reference, Section 13, for the full mechanic.

### Segment 6a — Crazy River (Section 13) — one-way, automatic entry with ≥1 Life Preserver
B, B, LP, S, B, LP, B, **CC**, **CC**, **CC**, B, B, (−1), B, S, B, (−1), **CC**, B → *(steps out of Crazy River back onto the main track, at the same convergence point Segment 6b ends at — that space is itself a Life Preserver space)*

19 spaces total. All 19 spaces are water for Life Preserver purposes — this includes both Stars, both Life Preserver spaces, and the four CC spaces (which sit in the river and carry their own coin action), not just the (−1) spaces.

*Note: the Crazy Coin Stack (the physical card deck players draw from) sits physically between Crazy River and the main path — this is the shared draw pile, separate from the four CC board spaces themselves.*

### Segment 6b — Main path (automatic route for players with 0 Life Preservers at the Junction)
B, M, B, **Fish Pond**, **Spiral Portal #1**, B, S, M, B *(**Smiley 1 entry**)*, B, LP *(convergence — same space as Segment 6a's end)*

### Segment 7 — Convergence to start of Sharky Shores
**Frowny 1 (send)**, S, **[5 OR 6 escape box]**, B, **Frowny 2 (send)**, **Checkered Portal #2**, S, B *(**Smiley 2 entry**)*, LP, B *(**Smiley 3 entry**)*, **Bridge (actual space here — see Section 6)**, B, **Spiral Portal #2**, B *(**Frowny 4 entry**)*, S, **Frowny 3 (send)**, M, **[1 OR 4 escape box]**, LP, B

### Segment 8 — Sharky Shores to Castle (Section 7)
*(Stepping-stone spaces function as normal Blank spaces, just visually distinct)*
B, B, **Frowny 4 (send)**, (−1), **Frowny 5 (send)**, (−1), B, Whirlpool, Whirlpool, **Dark Vortex** → **CASTLE**

**The Dark Vortex is the last space before the Castle.** Landing exactly on it sinks a player no matter what they hold, even a Golden Life Preserver; they hand every Life Preserver and Crazy Coin to the next player and re-emerge at Crazy Beach with nothing (taking the usual pickup if a Life Preserver is there) — see Master Rules Reference, Section 7.

---

## Smiley Directory

| # | Origin (send) | Destination (entry) |
|---|---|---|
| 1 | Segment 1, near Start | Segment 6b, alternate route |
| 2 | Segment 3, right after Mud Pond convergence | Segment 7, shared with nothing else |
| 3 | Segment 3, right before Crazy Beach Loop junction | Segment 7 |
| 4 | Segment 4, end of Crazy Beach Upper branch (the confirmed 8-space jump) | Segment 5, shared with Frowny 2's entry |

## Frowny Directory

| # | Origin (send) | Destination (entry) |
|---|---|---|
| 1 | Segment 7, right after the Crazy River/alternate convergence | Segment 2, Mud Pond Loop right branch |
| 2 | Segment 7 | Segment 5, shared with Smiley 4's entry |
| 3 | Segment 7 | Segment 3, before Crazy Beach Loop junction |
| 4 | Segment 8, Sharky Shores (1st of 2) | Segment 7, after the Bridge — **exactly 9 spaces back from its own send space** (verified by direct count; don't re-derive this on the fly) |
| 5 | Segment 8, Sharky Shores (2nd of 2 — the ~1/6-through jump) | Segment 2, Mud Pond Loop left branch |

## Portal Directory

| Type | Location #1 | Location #2 |
|---|---|---|
| Checkered | Crazy Beach Loop's branch-recombination space (Segment 4) — only teleports if landed on exactly, see the note there | Segment 7, shortly after the Crazy River/alternate convergence |
| Spiral | Segment 6b, 5 spaces into the standard route *(shifted from 6 — the Star that used to sit right after the Crazy River Junction was removed in the Crazy River redesign)* | Segment 7, shortly after the Bridge |

## Escape Box Directory

| Box | Location |
|---|---|
| 2 OR 3 | Segment 3, before Crazy Beach Loop junction |
| 5 OR 6 | Segment 7, right after the Crazy River/alternate convergence |
| 1 OR 4 | Segment 7, later, before Sharky Shores |

---

## Design Note (Resolved, updated for the Crazy River redesign)

The (−1) spaces are mechanically identical everywhere — no rules difference between Sharky Shores and Crazy River. The original visual distinction (an icon placed boldly in the middle of the space versus off to the side) was based on Risky Rapids' old guaranteed-Life-Preserver-on-entry design, which no longer describes Crazy River the same way: entry is still gated by Life Preserver count, but a player can end up mid-river with zero after a bump, same as always. Whether the physical art for Crazy River's two (−1) spaces should follow the old "bold, centered icon" treatment or something else is a print-asset decision, not a rules question — flagging it here since the underlying assumption that motivated the original choice has changed, even though the rule itself hasn't.
