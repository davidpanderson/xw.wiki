This is a sketch of how XW works.
Some of the ideas are from the paper
'Search Lessons Learned from Crossword Puzzles'
by Matt Ginsberg et al.:
https://cdn.aaai.org/AAAI/1990/AAAI90-032.pdf

## Word lists

Data structures for sets of words:
```c
typedef vector<char*> WLIST;
    // a list of words
typedef unordered_set<string> WSET;
    // a set of (vetoed) words; constant-time lookup
typedef vector<int> ILIST;
    // a list of indices into a WLIST (i.e. a subset of the words)
```

The word list and set of vetoed words are collected into a struct:
```c
struct WORDS {
    WLIST words[MAX_LEN+1];
    WSET vetoed_words[MAX_LEN+1];
    ...
```

## Pattern set memoization

A 'pattern' is a string in which each position
contains either a letter or '_',
which means any letter can go there.
If P is a pattern, W(P) denotes the set of words
matching that pattern.
For example, if P is 'a___r' then W(P) is the set of
five-letter words starting with 'a' and ending with 'r'.

To compute W(P) we scan through the words of that length and
do a pattern match for each.
This is slightly expensive, so we memoize (cache) the result each time.
The memory needed for this is negligible even for large grids.

This uses (for each word length) the following struct:
```c
struct PATTERN_CACHE {
    WLIST *wlist;
        // words of this length
    unordered_map<string, ILIST*> map;
        // cache of previously computed W(P)
    ILIST* get_list(char* pattern);
    ...
};
PATTERN_CACHE pattern_cache[MAX_LEN];
```

## Grid representation

A `SLOT` represents a slot.
It has a length N, and cells with positions 0 .. N-1.

A `LINK` identifies a cell in one slot with a cell in another slot.
```
struct LINK {
    SLOT *other_slot;       // NULL if no link
    int other_position;
```

A `SLOT` has an array (one entry per cell) of links to other slots:
```c
struct SLOT {
    LINK links[MAX_LEN];    // crossing slots
    ...
```

A `GRID` has a list of slots:
```c
struct GRID {
    vector<SLOT*> slots;
    ...
```

## Grid fill: data structures

As we fill the grid, we maintain a stack of slots that are filled
(all cells contain a letter).

For each slot we maintain

* A pattern `filled_pattern`.
For filled slots, this is the crossing letters
from filled slots that are lower on the stack.
For unfilled slots it's the crossing letters from all the filled slots.

* `compatible_words`, an `ILIST` of words that match the filled pattern.
This list is always non-empty.

If a slot is filled, we maintain

* `current_word`: the word currently in this slot.

* `next_word_index`: an index into `compatible_words`
indicating what word to try next.

## Grid fill: algorithm

To summarize: at any given point we have some filled slots,
and the unfilled slots have at least one word
that's compatible with the crossing letters from filled slots.

### Usable words

Suppose we have a slot S and a word W that's compatible
with S's filled pattern.
We say that W is 'usable' (for S) if:

* After filling S with W,
all the unfilled slots that cross S still have compatible words.
* W is not already being used in a filled slot.

The function `SLOT::find_next_usable_word()` finds the next
usable word in the slot's compatible list.
We use memoization.
Suppose, for example, that a 5-letter slot S has a crossing slot S`
at position 0,
and that the word `table` is unusable because S` has no
compatible words with a `t` in that cell.
Then no words starting with `t` are usable for S;
we can reject them immediately.

To keep track of this information,
we use a pair of 26-entry bitmaps for each position:
`usable_letter_checked` indicates whether we've checked
that letter in that position,
and `usable_letter_ok` indicates whether it was usable.

The check for duplicate words is done by scanning
the filled slots.
This could possibly be sped up by using
a hash table, i.e. `unordered_set`.

### Installing and uninstalling words

The function `GRID::fill_slot()` installs a word in a slot S.
For each 'new' letter in S (that is, not present in its filled pattern)
let S2 denote the crossing slot.
We add the new letter to S2's filled pattern
and compute its new compatible list
(or use the cached value if present).
It's possible that S2's filled pattern is now complete;
i.e. it contains no _s.
In that case we mark S2 and filled and push it on the filled stack.

The function `SLOT::remove_filled_word()` uninstalls a word from a slot.
It loops over the crossing slots S2,
updates S2's filled pattern with _ in the crossing position,
and updates S2's compatible list.
### Filling the next slot

The function `GRID::fill_next_slot()` selects an unfilled slot to fill.

It picks the unfilled slot S with the smallest set of compatible words.
Intuitively, we want to fill the hard slots sooner rather than later.

It then calls `S->find_next_usable_word()` to see if
there is a usable word for this slot.
If so, it installs the first usable word in S
and pushes S on the filled stack.

Otherwise, the function returns false.
This means that there are no solutions that extend
the current set of filled slots,
and we have to backtrack.

### Backtracking

The function `GRID::backtrack()` is called when
the current set of filled slots has no (more) solutions.

It uninstalls the word currently in S, the top slot on the stack.
If S has another usable word, it installs that word and returns.

If S has no more usable words, we pop it from the stack.
If the stack is now empty, we're done: all solutions have been enumerated.

At this point we could continue, finding the next usable word
for the new slot S2 at the top of the stack.
But this is a waste of time if S2 doesn't affect S.

Instead, we 'backjump' to the highest stack level that affects S.
S2 affects S if either

* S2 and S have a crossing word in common
* S2's current word was found
during the scan of S's compatible words, making it unusable.

### Top level algorithm

```
while true
    if all slots are filled
        output solution
        backtrack()
    if not fill_next_slot()
        if not backtrack()
            break
```
