This page contains a list of known issues. If you find a new issue, please report it in the [Issues](https://github.com/Alpha-DS/Client-side-Custom-Music-Disc-Fix/issues) tab.

## Cannot Fix
* A pause occurs if a custom music disc is shorter than the vanilla music disc
> Since music discs are managed on the server side, the next music disc will not be inserted into the jukebox before the vanilla music disc finishes. There is no easy way to obtain or predict the next disc's information.

## No Plans to Fix
* Music stops playing if a chunk is reloaded and a music disc item is on top of a jukebox
> This is a limitation of the item entity workaround. It may be possible to fix using an item entity's internal ID, but since this is a rather rare scenario and using IDs may bring unintended consequences, there are no plans to fix this at the moment.
* Music does not stop if a disc or jukebox is removed outside the client's render distance
> A fix may be possible if an alternate workaround is found, but at the moment, you can manually stop a song by placing and breaking any block where the song is playing.