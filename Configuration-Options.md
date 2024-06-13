This page documents the configuration options and their recommended use cases. For more information, check out the [technical overview](Technical-Overview) wiki page.

## Use Entity Item Workaround
**Default value**: True<br>
**Description**: Stops the music if a music disc spawns at the music's location.<br>
**Performance**: Called every time an entity tracker update packet is received.

When to enable:
* Recommended to leave on unless it causes conflicts or does not function as expected.

When to disable:
* If your world contains a large number of entities and this feature causes performance issues.
* If the feature somehow conflicts with your other mods.
* If the feature does not work as expected.

## Use Jukebox Breaking Workaround
**Default value**: True<br>
**Description**: Stops the music if a jukebox breaks at the music's location.<br>
**Performance**: Called every time a block update packet is received.

When to enable:
* Recommended to leave on unless it causes conflicts or does not function as expected.

When to disable:
* If breaking a large number of blocks causes performance issues.
* If the feature somehow conflicts with your other mods.
* If the feature does not work as expected.

## Synchronize Jukebox Particles
**Default value**: True_<br>
**Description**: Jukebox particles will synchronize with the client instead of the server.<br>
**Performance**: Called every time a block update packet is received.

When to enable:
* If you prefer the jukebox particles to match the client's music.

When to disable:
* If you want the particles to reflect the jukebox's server state.
* If the feature somehow conflicts with your other mods.
* If the feature does not work as expected.

## Simulate Hopper Support
**Default value**: True<br>
**Description**: Simulates hopper support for jukeboxes on the client for music playback.<br>
**Performance**: Called every time a new music disc is played or removed on the server.

When to enable:
* If you to simulate jukebox hopper support to make playlists.

When to disable:
* If your custom music discs are shorter than the vanilla music discs.
* If you do not plan on using jukeboxes with hoppers.
* If the feature somehow conflicts with your other mods.
* If the feature does not work as expected.