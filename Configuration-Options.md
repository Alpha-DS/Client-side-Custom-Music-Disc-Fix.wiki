This page documents the configuration options and their recommended use cases. For more information, check out the [technical overview](Technical-Overview) wiki page.

## Use Entity Item Workaround
**Default value**: True<br>
**Description**: Stops the music if a music disc spawns at the music's location.<br>
**Performance**: Called every time an entity tracker update packet is received.

When to enable:
* Recommended to leave on unless it causes conflicts or does not function as expected.

When to disable:
* If your world contains a large number of entities and this feature somehow causes performance issues (Not expected).

## Use Jukebox Breaking Workaround
**Default value**: True<br>
**Description**: Stops the music if a jukebox breaks at the music's location.<br>
**Performance**: Called every time a block update packet is received.

When to enable:
* Recommended to leave on unless it causes conflicts or does not function as expected.

When to disable:
* If breaking a large number of blocks causes performance issues.

## Synchronize Jukebox Particles
**Default value**: True<br>
**Description**: Jukebox particles will synchronize with the client instead of the server.<br>
**Performance**: Called every time a block update packet is received.

When to enable:
* If you prefer the jukebox particles to match the client's music.

When to disable:
* If you want the particles to reflect the jukebox's server state.

## Simulate Hopper Support
**Default value**: True<br>
**Description**: Simulates hopper support for jukeboxes on the client for music playback.<br>
**Performance**: Called every time a new music disc is played or removed on the server.

When to enable:
* If you to simulate jukebox hopper support to make playlists.

When to disable:
* If your custom music discs are shorter than the vanilla music discs.
* If you do not plan on using jukeboxes with hoppers.

## Disable Disc Attenuation
**Default value**: False<br>
**Description**: Disable attenuation for music discs allowing music to be listened anywhere in the world.<br>
**Performance**: Called every time a new sound is is played on the client.

When to enable:
* If you want to listen to music away from your jukebox without wanting to convert your ogg files to stereo.

When to disable:
* If you want to listen to music discs the vanilla way.
* If your sound files are already in stereo.