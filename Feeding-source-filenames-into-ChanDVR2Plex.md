ChanDVR2Plex can accept source filenames either on the command line, or on stdin.

Specifying source filenames the command line may be more convenient for ad-hoc processing of a handful of source
filenames, or something that can be easily expressed using shell wildcards.

But it's really meant to be fed from the `find` command. If the `-print0` option is given to `find`, and the `-0`
option to ChanDVR2Plex, then the files found by `find` will be passed to ChanDVR2Plex as zero-terminated strings
over the `stdout` -> `stdin` pipe.

For example:
```
find /home/video/Channels/TV -type f -iname '*.mpg' -links 1 -print0 | chandvr2plex -0 -x
```
This finds files in the hierarchy under `/home/video/Channels/TV` with the extension `.mpg` which have only one
hardlink and passes them, null-terminated, to ChanDVR2Plex, which then would pick up its configuration from the
config file in `/etc` and/or `~/.config/`, and process each filename using the specified template. The `-x` 
option to ChanDVR2Plex tells it to e**x**ecute the generated string, by passing it to the shell.

This uses the fact that new recordings have not been hardlinked into the Plex hierarchy yet (i.e. the link count is still 1) to identify and process new recordings.

This form of invocation is much faster than repeatedly calling ChanDVR2Plex, passing one source file at a time.
Since ChanDVR2Plex does some processing to set things up before processing the source filename. This is primarily processing the configuration files, then hashing the names of all the directories in `{destination}`. In the vast
majority of cases, this processing is the same on each invocation and is much more time-consuming than the actual
source file string manipulation, which very fast, as it all happens in memory. Reading configuration files and
the subdirectories of {destination} requires disk access, much slower than accessing in-memory structures.

Thus it is recommended that scripts use `find`, like in the example above, or a similar mechanism, to provide a list of source filenames to a single invocation of ChanDVR2Plex.