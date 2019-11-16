[![Codacy Badge](https://api.codacy.com/project/badge/Grade/68d3bc77c19b400693c30f07f6fe0fdf)](https://www.codacy.com/manual/paul-chambers/ChanDVR2Plex?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=paul-chambers/ChanDVR2Plex&amp;utm_campaign=Badge_Grade)

# ChanDVR2Plex

This tool uses some fancy text processing techniques to reformat filename
into another one. To be useful, this tool needs to be used with other Linux 
command line tools, e.g. to copy (or hardlink) files to their new location.

Since ChanDVR2Plex isn't actually doing the copy/hardlinking itself, it
cannot prevent the tool doing the copy from blindly overwriting an existing
high-quality file with a lower quality one. Thus it's best to have your
template generate a destination filename that won't overwrite any existing
files.

**Caution:** If you are new to the linux command line, and/or are unfamiliar
with common linux tools like 'find', I wouldn't recommend this as a good first
project because of the danger of overwriting existing files.

Please exercise caution, particularly if you aren't proficient with Linux.
It is your responsibility to understand what this tool does, and any tools
you use with it.

**Note:** this tool was written for a Linux environment. It *should* work
fine inside WSL (Windows Services for Linux), but has had little testing
there.


## OK, but what does it *do?*

In a nutshell, it's a specialized string manipulation tool. You feed it
the name of a media file, it parses out the series, season, episode,
episode title, etc. from the name, and provides a 'template' system 
that allows you to easily reassemble a new name for the destination
from the parts it extracted from the source filename.

*That sounds like something you could do with `sed` or `awk`. So why
write this?*

The pattern matching is done in a loose/fuzzy way that would be 
impractical to do in bash script or command-line string manipulation
tools.

It uses a fundamentally different technique - character-mapped hashing -
rather than the usual simple character-by-character string comparison or
regular expression methods.
 
See "How does it work?", if you're curious about the details.