# Readable source for the golfed entrypoint

The entrypoint `main.ts` is a single golfed line. Expanded, it does:

1. Load Node's `fs` module and take the first (only) file in `/input`.
2. Read that file as UTF-8 text.
3. Strip the first line, which holds the count header, with
   `replace(/^.*\n/, '')`.
4. Encode every maximal run of the same capital letter with one regex
   pass: `/([A-Z])\1*/g` matches a letter plus all its immediate repeats,
   and the callback emits the run length followed by the letter, so
   `AAAB` becomes `3A1B`.
5. Write the result to `/output/`, naming it after the input file with
   its last two characters replaced by `out` (`.in` becomes `.out`).

The regex does the whole encode because a run-length code only needs
maximal runs, and a backreference match is maximal by construction:
the engine extends `\1*` as far as the same letter continues, then the
next match starts exactly where the previous run ended. No state, no
loop counters, and no per-character branching are needed.

Edge cases checked against the kit examples: a single letter encodes as
`1X` (the count is always printed, even for runs of one), a run longer
than nine prints its full multi-digit count, and the header line is
removed before encoding so its digits never leak into the output. The
input alphabet is capital letters only, which is why the character
class stays `[A-Z]` instead of a wider, longer class.
