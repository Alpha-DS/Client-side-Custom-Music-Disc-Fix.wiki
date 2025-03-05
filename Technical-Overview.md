## Background Information
To understand how the mod works on the client-side, we need to examine how Minecraft handles jukeboxes and sound. Minecraft operates on a _Client-Server_ architecture, where the client manages tasks unique to each player (like world rendering, sound playback, and resource packs), while the server ensures all players are synchronized. This includes managing mobs, block placements, and jukebox playback. Because jukebox playback is handled server-side, a complete fix can't be implemented on the client alone, but we can use workarounds based on available client-side information.

Since version 1.19.4, Mojang added hopper support for jukeboxes, shifting the responsibility for jukebox playback to the server. The server has hardcoded music disc lengths, so it knows when to stop the current disc and play the next one. This causes custom music discs to stop if they exceed the length of a vanilla disc.

### How Jukeboxes Work
### NOTE: Some of these functions are changed in 1.21.4, but the main concepts still apply
Jukeboxes are controlled by the server. When a jukebox starts or stops playing, the server sends a _packet_ to the clients instructing them to play or stop the music. Specifically, a WorldEvent packet with event ID 1010 (play) or 1011 (stop) is sent. These packets trigger the _playSong_ method on the client, which stops any current song and plays the new one.

![technicaldiagram](https://github.com/Alpha-DS/Client-side-Custom-Music-Disc-Fix/assets/145197049/1c987419-00f9-4fed-88e0-ab1aff05663a)

On the client, the _playingSongs_ map keeps track of playing music discs, using the block position as the key and a _SoundInstance_ as the value. A SoundInstance is essentially a sound object that can be played. The map ensures only one music disc plays at a specific block at a time.

## The "Fix"
The straightforward way to fix this issue is to modify the playSong method so it doesn't stop the current song if one is playing. The SoundInstance should only be removed when the song ends on the client. This is the default behavior if all configuration options are disabled. However, this introduces issues like songs continuing to play even if the disc is removed or the jukebox is broken. Therefore, several workarounds are implemented to detect the end of playback on the client-side. Note that these workarounds are not perfect and may have side effects.

#### Using Item Entities
When a music disc is removed from a jukebox, a music disc item entity is created near the jukebox. This workaround checks if an item entity is a music disc and, if so, determines if there's a song playing at the block position by reversing the offset. Although Minecraft applies a random offset to the item's dropped position, it's small enough to accurately determine its origin if dropped from a jukebox.

Since item entities are managed on the server, this workaround has limitations. For example, an item entity might appear "new" to the client if it's re-rendered, which could prematurely stop the music. This should be rare, though.

#### Using Block Breaking
Another workaround is to check if a block that's broken has a song playing. This is straightforward and ensures that if a jukebox is destroyed, the music stops.

#### Jukebox Hopper Simulation
This mod also includes an option to simulate hopper support for jukeboxes. The client stores a list of SoundInstances if a song is already playing when a new song packet is sent by the server. When the current song ends, the client plays the next song on the list.

#### Jukebox Particles Synchronization
When a jukebox is playing a music disc, the server sends note particles to the clients every second. This option lets the client handle the particle display. After receiving and verifying the first jukebox particle, the client synchronizes and renders the particles locally with the music, ignoring further particle packets from the same jukebox.

#### Disable Disc Attenuation
If the option is enabled, the mod alters the metadata of a sound instance right before it is scheduled to play.
