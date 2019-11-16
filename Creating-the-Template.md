The 'template' describes the form of the string that this tool should
output. The component parts are substituted in the appropriate place
where you put something like "{episode}". There are quite a number of
these parameters:

| parameter name | description |
|---             |---          |
| {source}       | The path to the source file, as passed to this tool. |
| {path}         | The 'dirname' part of the source (no trailing slash) |
| {basename}     | The 'basename' of the source (without the extension) |
| {extension}    | The extension. separate so that if what you want to do is convert containers, you can use something like {path}/{basename}.mkv |
| {series}       | The raw name of the series (as extracted from the source |
| {season}       | Always at least two digits, zero-padded |
| {seasonfolder} | If the season is zero, this will be "Specials", otherwise equivalent to "Season {season}"
| {episode}      | Always at least two digits, zero-padded |
| {title}        | The episode title |
| {destseries}   | This is the target folder that the tool determined, by a fuzzy match, is the right destination for the file.<br> More details below. |
| {destination}  | The destination directory for the file. Also used as part of the fuzzy matching | 
| {firstaired}   | the date this episode first aired *(specific to Channels DVR files)* |
| {daterecorded} | the date/time Channels DVR recorded this *(specific to Channels DVR files)* |
| {template}     | it's a parameter too, though you can't use it in a template |

This is only the predefined list of parameters that the parsing will
pre-populate automatically - except for {destination} and {template},
which need to be defined by the user. They can either be defined on the 
command line, or in a config file - the tool looks for
`/etc/ChanDVR2Plex.conf` and `~/.config/ChanDVR2Plex.conf`, then will
process the config file defined by the `-c` command line option, before
finishing with any command line options. Parameters can be defined
multiple times, the last one wins. So you could, for example, define a
a default {title} as '(unknown)' in a config file, and it would be used
if the file name parsing didn't find an episode title.

You may also define your own parameters in the config file, and use them
in the template. And if the output-building code can't find a parameter
name that matches in its dictionaries, it will also look for an
environment variable with that name (case-sensitive, in this case). So
{HOME} will be replaced by the path to the user's home directory (i.e.
 the equivalent of '~')

The assumption is that a config file would contain at least the
{destination} and {template} parameters, since those are likely to be
the consistent on a given machine. For example. `/etc/chandvr2plex.conf`
might contain:
```
destination = /home/video/TV
template = "{source}" "{destination}/{destseries?@/}{seasonfolder?@/}{destseries?@ }{season?S@}{episode?E@:-}{title? @}{extension}"
```
So assuming that the source file was 
`/home/Channels/TV/Person of Interest/Person of Interest S02E16 2013-02-21 Relevance 2018-12-30-0000.mpg` 
and a directory existed called `/home/video/TV/Person of Interest (2011)`
then that template would output:
 
 `"/home/video/TV/Person of Interest/Person of Interest S02E16 2013-02-21 Relevance 2018-12-30-0000.mpg" "/home/video/TV/Person of Interest (2011)/Season 02/Person of Interest (2011) S02E16 Relevence.mpg"`
 
 but perhaps more impressive is that a source file of `/home/paul/downloads/person.of.interest.2x16.relevence.mpg`
  would also create the same destination of 
  `"/home/video/TV/Person of Interest (2011)/Season 02/Person of Interest (2011) S02E16 Relevence.mpg"`

**Caution:** It's a good practice to include something in the template
that is guaranteed to make the generated name unique, so that it won't
overwrite an existing file in the destination (potentially a lower
quality version). Since Channel DVR recordings have a .mpg extension,
you'll probably be OK, but better safe than sorry.

### Conditional Expansions
*But wait, what on earth does {episode?E@:-} mean?*

When a parameter isn't defined, it expands to nothing. Which is all well
and good, except if there are some surrounding characters that need to
disappear too. {episode?E@:-} means 'if {episode} is defined, output 'E'
followed by the contents of {episode}, otherwise output just '-'.
Similarly {seasonfolder} would normally be seen in a template written
as {seasonfolder?@/} so that the path separator is only included if 
{seasonfolder} is defined.

This is akin to the trinary operator in C, if you're a programmer -
up to the '?' is the thing to test, after the '?' and before the ':'
or '}' is the string to output if it is defined ('true'), between the
':' and '}' is the string to output if it isn't defined ('false').
Where an '@' appears, insert the value of the parameter.