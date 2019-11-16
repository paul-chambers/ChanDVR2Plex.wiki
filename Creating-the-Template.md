The 'template' describes the form of the string that this tool should
output. The component parts are substituted in the appropriate place
where you put something like "{episode}". There are quite a number of
these parameters:

| parameter name | description |
|---             |---          |
| **{template}**     | it's a parameter too, though you can't use it in a template |
| **{destination}**  | The root destination directory, which contains the directories for each series. | 
| {source}       | The path to the source file, as passed into this tool. |
| {path}         | The 'dirname' part of the source (without a trailing slash) |
| {basename}     | The 'basename' of the source file (without the extension) |
| {extension}    | The source file's extension. It is separate so that if you want to convert containers, you can use something like {path}/{basename}.mkv |
| {series}       | The raw name of the series (as extracted from the source) as was matched with {destseries} |
| {destseries}   | This is the target subdirectory determined by a fuzzy match against the list of existing folders in {destination}. |
| {season}       | Always at least two digits (zero-padded). May not be set if not found is the {source} |
| {seasonfolder} | If the season is zero, this will be "Specials", otherwise equivalent to "Season {season}"
| {episode}      | Always at least two digits (zero-padded). May not be set if not found is the {source} |
| {title}        | The episode title |

{destination} and {template} must be provided by the user, and ChanDVR2Plex will exit with
an error if they are not. The remaining parameters are automatically populated by parsing
the {source} that was provided as input.

Parameters can be defined on the command line, or in a config file. ChanDVR2Plex first
looks for `/etc/chandvr2plex.conf` and processes it if it exists. The same is then done for 
`~/.config/chandvr2plex.conf`. Then any config file specified using the `-c` option on the
command line is processed. Finally, the other options on the command line are processed.

Parameters can be (re)defined multiple times, the last one wins. So you could, for example,
define a default {title} as '(unknown)' in a config file, and it would be used if the file
name parsing didn't find an episode title.

You may also define your own parameters, and refer to them in the template. If the
{template} refers to a parameter that isn't defined, then it checks if there is an
environment variable with that name (case-sensitive, in this case). For example, {HOME}
will be replaced by the path to the user's home directory (i.e. the equivalent of '~'
in the shell).

The assumption is that a config file would contain at least the {destination} and
{template} parameters, since those are likely to be consistent on a given machine.

For example. `/etc/chandvr2plex.conf`on my machine contains:
```
destination = /home/video/TV
template = mkdir -p "{destination}/{destseries}{seasonfolder?@/" && ln "{source}" "{destination}/{destseries?@/}{seasonfolder?@/}{destseries?@ }{season?S@}{episode?E@:-}{title? @}{extension}"
```
So assuming that a directory existed named `/home/video/TV/Person of Interest (2011)`, if given the source file 
`/home/Channels/TV/Person of Interest/Person of Interest S02E16 2013-02-21 Relevance 2018-12-30-0000.mpg`
then that template would output:
 
`mkdir -p "/home/video/TV/Person of Interest (2011)/Season 02/" && "/home/video/TV/Person of Interest/Person of Interest S02E16 2013-02-21 Relevance 2018-12-30-0000.mpg" "/home/video/TV/Person of Interest (2011)/Season 02/Person of Interest (2011) - S02E16 - Relevence.mpg"`
 
Perhaps more impressive is that providing a source file of `/home/paul/downloads/person.of.interest.2x16.relevence.mpg`
would create the same output, too. The case differences, period separators, and missing the year suffix would not confuse the matching method.

**Caution:** It's a good practice to include something in the template that is
guaranteed to make the generated name unique, so that it won't unintentionally
overwrite an existing file in the destination (with potentially a lower quality
version). Since Channel DVR recordings have a .mpg extension, you'll probably
be OK, but better safe than sorry.

### Conditional Expansions
*But wait, what on earth does {episode?E@:-} mean?*

When a parameter isn't defined, it expands to nothing. Which is all well
and good, except if there are some surrounding characters that need to
disappear too. {episode?E@:-} means 'if {episode} is defined, output 'E'
followed by the contents of {episode}, otherwise output just '-'.
Similarly {seasonfolder} would normally be seen in a template written
as {seasonfolder?@/} so that the path separator is only included if 
{seasonfolder} is actually defined.

if you're a programmer, this is akin to the trinary operator in C.
Up to the '?' is the parameter to test, after the '?' and before the ':'
or '}' is the string to output if it is defined ('true'), between the
':' and '}' is the string to output if it isn't defined ('false').
Where an '@' appears, insert the value of the parameter.