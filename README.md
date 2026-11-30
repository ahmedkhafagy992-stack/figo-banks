# figo-banks
Quiz question banks (JSON) read by the Figo apps. Each app loads its file in the background, caches it, and falls back to its built-in questions when offline.

Format: {"version": N, "items": [...]}. Bump `version` when you change a file.

Files:
- millionaire.json: Millionaire quiz (items: q, a[4] with the correct answer first, c, l 1-3)
- ahly.json: Al Ahly history quiz (items: q, a[4] correct first, l 1-3, i)
- guess.json: Guess the player (items: n, nat, pos, by, cl)
- football.json: Football quiz (items: c, q, a, w[3], l, id)
