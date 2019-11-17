The tool uses character-mapped hashing to do comparisons. The hashing is
modified by mapping each character through a mapping table first, so
that particular characters can be mapped to another, or ignored
completely. For example, upper case characters are mapped to lower case,
so "UPPER" has the same hash as "upper" or "UpPeR"

' ', '.', ''', '-', and '_' are treated as potential separators, and do
not contribute to the hash.

There are in fact two character maps used for hashing. One for finding
patterns, and another for looking up parameters. The only difference is
that the parameter mapping preserves digits, i.e. it doesn't map all
digits to zero, which is necessary for the pattern mapping.

When it starts, ChanDVR2Plex builds up a list of hashes for the names of
the directories found in the {destination} directory.

The matching algorithm is not phased by differing case, missing
apostrophes, presence or absence of a year or country (e.g.
`hells_kitchen` will match a directory named `Hell's Kitchen (US)` in
the destination.

This is particularly useful for the worst offenders. For example, if you
have a destination folder called `Marvel's Agents of S.H.I.E.L.D. (2013)`.
The fuzzy matching can deal with something in the source like
`marvels.agents.of.shield` and still put it in the correct folder.

This fixes all-lowercase series for example, or random `Of`/`of` confusion
(or `MythBusters` vs. `Mythbusters`)

Some characters are often dropped, like apostrophes or the trailing
period of an acronym, like S.W.A.T., so those are ignored. `Marvel's`
matches `marvels`, `swat` or `S.W.A.T` matches `S.W.A.T.`

All digits are mapped to '0' (though only for the pattern matching), so
we have a constant hash for patterns like S02E10, S01E05, etc. This
allows us to easily find the several patterns we're looking for, very
efficiently. Those patterns are mostly season/episode patterns: S_nn_E_nn_,
S_nnnn_E_nn_, _n_X_nn_, _nn_X_nn_ and a few less-common variations. We also identify
nnnn-nn-nn as the pattern for the 'first aired' date for Channels DVR
recordings, along with nnnn-nn-nn-nnnn for the date recorded.

Internally, there are three 'dictionaries' used for searching, each
being a simple key-value list, using the hash as the key. The 'main'
dictionary contains all the parameters that will remain the same for
the entire run. This is the dictionary populated from the config files
and command line options. There is a 'file' dictionary, which contains
the parsed value for the last source parsed. This is discarded and
rebuilt for each source, so per-file values don't carry over from one
source to the next.

The third dictionary is the 'series' one, which is populated with hashes
of the directory names that it finds by doing a scan of the `{destination}`
directory. The assumption is that these are essentially the canonical
names/destinations for the known TV series. For a given series directory,
there may be more than one dictionary entry, as the hash without the
year or country is included, as well as with it included. So the hash
for `Person of Interest` is stored as well as `Person of Interest (2011)`,
both pointing to the target `Person of Interest (2011)` directory.
Thus either form will match, and point to the right destination directory.
This is the mechanism behind the `{destfolder}` parameter.