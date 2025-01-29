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


## Grid fill: data structures

As we fill the grid, we maintain a stack of slots that are filled.

For each slot we maintain

* A pattern `filled_pattern`.
For filled slots, this is the crossing letters
from filled slots that are lower on the stack.
For unfilled slots it's the crossing letters from filled slots.

* `compatible_words`, an `ILIST` of words that match the filled pattern.

If a slot is filled, we maintain

* `next_word_index`: an index into `compatible_words`
indicating what word to try next.

* `current_word`: the word currently in this slot.

## Grid fill: algorithm
