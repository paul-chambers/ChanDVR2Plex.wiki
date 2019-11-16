[![Codacy Badge](https://api.codacy.com/project/badge/Grade/68d3bc77c19b400693c30f07f6fe0fdf)](https://www.codacy.com/manual/paul-chambers/ChanDVR2Plex?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=paul-chambers/ChanDVR2Plex&amp;utm_campaign=Badge_Grade)

# ChanDVR2Plex

**Caution:** If you are new to the linux command line, and/or are unfamiliar
with common linux tools like 'find', I wouldn't recommend this as a good first
project because of the danger of overwriting existing files.

This tool uses some fancy text processing techniques to reformat filename
into another one. To be useful, this tool needs to be used with other Linux 
command line tools, e.g. to copy (or hardlink) files to their new location.

Since ChanDVR2Plex isn't actually doing the copy/hardlinking itself, it
cannot prevent the tool doing the copy from blindly overwriting an existing
high-quality file with a lower quality one. Thus it's best to have your
template generate a destination filename that won't overwrite any existing
files.

You must accept responsibility for your configuration and use of this tool,
and accept that data loss is a possibility. Be careful when using this tool.

**Note:** this tool was written for a Linux environment. It *should* work
fine inside WSL (Windows Services for Linux), but has had little testing
there.

## Why does this exist?

I'm a long-time user of [Plex](https://plex.tv/), and use related tools to
supply content for the Plex content library. Plex has a preferred way it
likes to see the library organized, and things generally go more smoothly
if everything uses the same organization and naming strategy.

I'm also a fan of the [Channels DVR](https://getchannels.com/dvr-server/), 
which is particularly well implemented and has some features that I find
particularly useful. It keeps its recordins in a private directory, and
while it is well-orgainized, it's in a way that's a little different to
the structure that Plex prefers. Most importantly, Channels DVR 'owns'
the files in that folder, and other software must respect that, and not
'pull the rug out' from under Channels by messing with those files.

While you could point Plex at the Channels directories holding the
recordings, and Plex will figure things out. But it should treat those 
directory contents as read-only, otherwise Plex will be altering files
that Channels owns.
 
*So,* I initially wrote a shell script that hardlinked the recordings
Channels DVR made in its private directory into the 'right place' in
my Plex library. A hard link doesn't use any more disk space, but does
mean the hard link in the Plex Library can bre moved and/or renamed
without affecting the one in the Channels DVR 'private' directory.
The inverse is also true - the Channels DVR can delete its file in
the 'private' directory, but the other link to it in the Plex library
will remain. Which is very handy if you want to tell Channels DVR to
'only keep *n* episodes' (or [kmttg](https://sourceforge.net/projects/kmttg),
for that matter).

*Problem solved, right?* Well, mostly...

The biggest issue with such a simple approach is that the world 
hasn't yet settled on how a series is named, and possibly never will.
For example, a series like "Marvel's Agents of S.H.I.E.L.D." there
are a number of variations on that title that you'll see in the wild.
Variations like "Marvel's Agents of S.H.I.E.L.D. (2013)", or 
"Marvels Agents of S.H.I.E.L.D" (no single quote, no trailing period),
all the way to "marvels.agents.of.shield".
 
If that isn't accounted for, then differently-named directories will
accumulate, containing episodes of the same series, often duplicates.
This only gets worse as the number of content sources increases.

Not good. This is the itch this tool scratches.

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

It uses a fundamentally different technique - character-mapped hashing
- than the usual simple character-by-character string comparison or
regular expression methods.
 
See "How does it work?" below, if you're curious about the details.