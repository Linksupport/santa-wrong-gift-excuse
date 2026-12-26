# NOTES.md — Santa's Funniest Excuse for the Wrong Gift

## Round 1 — brainstorm (8+ candidates with char counts)

Angles avoided unless twisted: plain "elves messed up", plain GPS joke,
plain naughty-list joke.

1. (64) Ho ho ho — my reindeer unionized and refused the next-day route.
2. (76) I checked the list twice; turns out I was holding it upside down both times.
3. (70) Elf HR moved you to the 'nice, but ambiguous' pile at the last minute.
4. (71) Wrong gift? No, it's a test — you're on the 'figuring it out' list now.
5. (79) My sleigh's GPS said 'turn left at the chimney,' and your chimney was creative.
6. (75) The reindeer ate my route map, so I've been flying by digestive suggestion.
7. (75) I left your real gift under the wrong chimney — blame the milk and cookies.
8. (81) That's not the wrong gift; it's the gift you deserve, you just don't know it yet.
9. (76) Cookies were a little spiked, and the sack of presents got the better of me.
10. (77) Elves outsourced the sorting to a cat, and your box went to its napping spot.

## Round 2 — critique of top 3, tighten

Top 3: #2 (upside-down list), #4 (test), #8 (gift you deserve).

- #2 "checked the list twice" hits Santa's own ritual, specific and
  self-deprecating; lands instantly. Best Santa voice: he owns the mistake
  with a straight face. Winner. Tighten: "both times" -> "every time"?
  "checked it twice" is the classic cadence; keep.
- #4 flips the blame onto the child ("you're on a list") — a bit mean,
  weaker Santa warmth; slower landing. Cut.
- #8 gaslights the recipient; clever but not "excuse" enough, reads smug.
  Cut.

Final: keep #2 essentially as-is. Minor: replace "turns out I was holding
it upside down both times" -> "turns out it was upside down both times"
(3 chars shorter, same laugh, cleaner).

## Final — constraint-by-constraint verification

- One line only: yes, single line + newline.
- Char count: 66 chars (no newline) ≤ 200. Verified via python len().
- English, Santa's own voice: yes, "checked the list twice" is his ritual.
- Is it really Santa's excuse for the wrong gift: yes — the list was
  upside down, so every gift went to the wrong person.
- Clean wording: yes, no profanity.
- stdlib only: yes, only `os`.
- Writes /output/entry.txt, honours MAKEFUN_OUTPUT_DIR: yes, tested with
  MAKEFUN_OUTPUT_DIR=/tmp/opencode/santa-test.
- Why it wins: owns the mistake self-deprecatingly with a classic
  list-checking cadence; specific (upside-down list), lands instantly,
  unmistakably Santa, no stale elf/GPS/naughty-list cliche.
