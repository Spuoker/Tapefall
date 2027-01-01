# Tapefall

A new substring search algorithm by Spuoker, 2027. Finds every place a word starts in a text, overlapping ones too. Any bytes will do.

## Method

1. **Tapes.** Every place where the word may have begun is a tape. Tapes overlap, so only the oldest is compared with the text. When it falls, the next one continues from the same letter.
2. **Range.** If the word repeats itself, the waiting tapes stand at equal steps. While the text keeps the same period, the whole run of matches is reported at once.
3. **On guard only where needed.** A tape waits only where a place begins within what was already read. Until such a place is met, nothing is prepared for the tapes.
4. **Skip.** While no tape waits, two letters of the word that seldom stand together are looked for with wide instructions. In a long text they are chosen by samples of the text itself. A word of 256 letters and more goes by leaps of up to 2045 letters. A word of up to 32 letters that overlaps itself by less than half is compared whole without leaving the skip, and one of up to 64 where it is met often.

Time O(text + word), overlapping places included. Extra memory O(word), only when a tape waits, and 32 KB for the leaps.

Taken from others: skipping by rare letters (memchr), leaps (Boyer-Moore-Horspool), the table that tells where the next tape stands (Knuth-Morris-Pratt). New here: the run of matches told at once, the tapes asked only where one really waits, and how all of it works together.

## Compared with others

GB/s, higher is better. All places, overlapping ones too, gathered in a list; the others are restarted one letter after each match. Ryzen 5 5500, one thread, Linux (WSL). memchr 2.8.4, StringZilla 5.3.2, glibc `memmem`. All found the same number of places. The upper rows are where Tapefall is strongest, the lower ones where it loses. Bold: the best, and what is within 3% of it.

| Word | Text | Tapefall | memchr | StringZilla | memmem |
|---|---|---|---|---|---|
| `a` × 50 | `a` × 3 000 000 | **0.87** | 0.02 | 0.03 | 0.02 |
| 60 letters | Fibonacci word, 3 MB | **3.42** | 0.60 | 0.78 | 0.47 |
| 300 letters | random DNA, 3 MB | **22.7** | 1.67 | 5.86 | 0.42 |
| 100 000 letters, found once | source code, 6.7 MB | **52.2** | 19.9 | 21.9 | 14.8 |
| 2000 letters, found once | source code, 6.7 MB | **142** | 61.1 | 22.1 | 25.1 |
| 1 000 000 letters, found once | source code, 6.7 MB | **44.8** | 2.69 | 19.8 | 2.04 |
| `e` | source code, 6.7 MB | **3.81** | 2.41 | 1.23 | 1.18 |
| 40 letters | random DNA, 3 MB | **6.81** | 1.65 | 5.89 | 3.24 |
| 24 letters | random `a` and `b`, 3 MB | **2.95** | 1.18 | 2.59 | 0.63 |
| `return` | source code, 40 KB | **38.2** | 34.3 | 26.9 | 5.99 |
| 50 letters, back to back | 3 MB | **7.17** | 1.49 | 6.77 | 1.27 |
| `the` | source code, 6.7 MB | **11.1** | 8.66 | 10.6 | 2.01 |
| 8 letters | random DNA, 3 MB | **6.69** | 3.85 | 6.48 | 1.72 |
| `zzqqxx`, absent | source code, 100 MB | **22.2** | **21.8** | 19.7 | 6.99 |
| four spaces | source code, 6.7 MB | 1.09 | 1.08 | **1.22** | 0.36 |
| 480 letters, absent | source code, 100 MB | 51.9 | 21.4 | 17.5 | **64.8** |
| 52 letters | the same with one letter wrong each time, 3 MB | 8.77 | 2.46 | **14.0** | 4.79 |
| `the` | source code, 1 KB | 8.95 | **15.4** | 12.9 | 2.49 |

## Try it

`search.exe` is for Windows, `search-linux` for Linux, x86-64. Nothing to install.

```
search WORD PATH             lines where the word stands, in a file or in every file of a folder
search WORD PATH -count      how many
search WORD FILE -measure    the speed on your machine, checked against letter-by-letter search
```

On Linux first: `chmod +x search-linux`.

## The code

The method is one file, `search.tr`, with one function, `find_all(text, word)`. `main.tr` is the program around it. Written in Tres, a language of the same author; its compiler is not public yet.

## License

0BSD
