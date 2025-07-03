# SoundtrackController

This is a comprehensive documentation for the SoundtrackController module, a powerful audio management system  for Roblox experiences that handles music playback, playlists, sounds effects and volume control.

## Overview
SoundtrackController is a modular system designed to manage all audio aspects of your Roblox experience. It provides an organized way to play background music, create and manage playlists depending on the situation (separate playlists for browsing menus and playing the game for example), handling sound effects, and controlling volume levels. The module creates separate sound groups for music and sound effects, making it easy to adjust their volumes independently.  

# Initialization
## SoundtrackController.new()
Creates a new instance of the SoundtrackController

```lua
local SoundtrackController = require(path.to.SoundtrackController)
local SoundSystem = SoundtrackController.new()
```
**Returns a new SoundtrackController instance with default settings:**

- Master Volume: 1 (100%)
- Music Volume: 0.8 (80%)
- SFX Volume: 1 (100%)
- CrossFade Duration: 2 seconds
- FadeIn Duration: 1 second
- FadeOut Duration: 1 second

# Music Controls
**PlayMusic(SoundId, Options)**
Plays a music track with optional effects
```lua
local Sound = SoundSystem:PlayMusic("rbxassetid://1234567890", {
    Volume = 0.5,
    Loop = true,
    PlaybackSpeed = 1.2,
    FadeIn = true,
    FadeInDuration = 3
})
```
**Parameters:**
SoundId (string): The Roblox asset ID of the sound

Options (table, optional):
- Volume (number): Volume level, defaults to SoundtrackController's MusicVolume
- Loop (boolean): Whether the track should loop
- PlaybackSpeed (number): Playback speed multiplier
- FadeIn (boolean): Whether to fade in the track
- FadeInDuration (number): Duration of fade-in in seconds

**Returns:**
- The sound instance that was created

# StopMusic()
Stops the currently playing music track.
```lua
SoundSystem:StopMusic()
```

# FadeOutMusic()
Fades out music, then stops.
```lua
SoundSystem:FadeOutMusic()
```

# PauseMusic()
Pauses the currently playing music track.
```lua
SoundSystem:PauseMusic()
```

# CrossFadeToMusic(SoundId, Options)
Smoothly transitions from the current music track to a new one.

```lua
local NewMusic = SoundSystem:CrossFadeToMusic("rbxassetid://1234567891", {
    Loop = true,
    PlaybackSpeed = 1.0,
    Volume = 0.7,
    CrossFadeDuration = 3
})
```
**Parameters:**
SoundId (string): The Roblox asset ID of the new sound
Options (table, optional):
- Volume (number): Volume level, defaults to SoundController's MusicVolume
- Loop (boolean): Whether the tracks should loop
- PlaybackSpeed (number): Playback speed multiplier
- CrossFadeDuration (number): Duration of the crossfade in seconds.

**Returns:**
- The new sound instance that was created

# Playlist Management
**CreatePlaylist(Name, Tracks, Settings)**
Creates a new playlist with the specified tracks and settings.
```lua
SoundSystem:CreatePlaylist("PlaylistName", {
    "rbxassetid://1111111111",
    "rbxassetid://2222222222",
    "rbxassetid://3333333333"
}, {
    Shuffle = true,
    Repeat = true,
    CrossFade = true
})
```
**Parameters:**
- Name (string): The name of the playlist
- Tracks (table): Array of sound IDs
Settings (table, optional):
- Shuffle (boolean): Whether to shuffle the playlist
- Repeat (boolean): Whether to repeat the playlist when finished
- CrossFade (boolean): Whether to crossfade between tracks

# AddToPlaylist(PlaylistName, SoundId, Index)
Adds a track to an existing playlist.

```lua
SoundSystem:AddToPlaylist("PlaylistName", "rbxassetid://4444444444") -- Add to end
SoundSystem:AddToPlaylist("PlaylistName", "rbxassetid://5555555555", 2) -- Insert at position 2 in the playlist
```

**Parameters:**
- PlaylistName (string): Name of the playlist
- SoundId (string): The Roblox asset ID to add
- Index (number, optional): Position to insert the track (if omitted, adds to the end)

# RemoveFromPlaylist(PlaylistName, Index)
Removes a track from a playlist at the specified index.
```lua
SoundSystem:RemoveFromPlaylist("PlaylistName", 3) -- Removes the third track in the playlist.
``` 
**Parameters:**
- PlaylistName (string): Name of the Playlist
- Index (number): The index of the track to remove

# PlayPlaylist(PlaylistName, StartIndex)
Begins playing a playlist from the specified index.

```lua
SoundSystem:PlayPlaylist("PlaylistName") -- Start from the beginning
SoundSystem:PlayPlaylist("PlaylistName", 3) -- Start from the third track.
```
**Parameters:**
- PlaylistName (string): Name of playlist to play
- StartIndex (number, optional): The track index to start from, defaults to 1

# PlayPlaylistTrack()
Internal function that plays the current track in the active playlist.

# NextTrack()
Advanced to the next track in the current playlist.

```lua
SoundSystem:NextTrack()
```

# PreviousTrack()
Goes back to the previous track in the current playlist.

```lua
SoundSystem:PreviousTrack()
```

# ShufflePlaylist(PlaylistName)
Randomly reorders the tracks in the specified playlist.

```lua
SoundSystem:ShufflePlaylist("PlaylistName")
```
**Parameters:**
PlaylistName (string): Name of the playlist to shuffle

# Ambient Sounds

## PlayAmbientSound
Plays an ambient sound with the given options.
```lua
function SoundtrackController:PlayAmbientSound(SoundId, Options)
```

**Parameters**
- SoundId (string): The Roblox asset ID of the sound to play.
**Options** (table, optional): Configuration options including:
- Volume (number): Sound Volume (0-1). Default: self.AmbientVolume
- Loop (boolean): Whether the sound should loop. Default: true.
- PlaybackSpeed (number): Playback speed multiplier. Default: 1.
- ReverbType (Enum.ReverbType): Adds reverb effect to the sound.

**Returns:**
- Table containing sound object and configuration.

## StopAmbientSound(SoundId)
Immediately stops an ambient sound with the specified ID.
```lua
function SoundtrackController:StopAmbientSound(SoundId)
```

**Parameters:**
- SoundId (string): The ID of the ambient sound to stop.

## FadeOutAmbientSound(SoundId, Duration)
Gradually fades out ambient sound and then stops it.
```lua
SoundController:FadeOutAmbientSound(SoundId, Duration)
```

**Parameters:**
- SoundId (string): The ID of the ambient sound to fade out.
- Duration (number, optional): Fade-out duration in seconds. Default: self.FadeoutDuration

**Returns:**

- The TweenService tween object, or nil if the sound was not found.

## StopAllAmbientSounds
Immediately stops all currently playing ambient sounds.
```lua
SoundtrackController:StopAllAmbientSounds()
```

## FadeOutAllAmbientSounds(Duration)
Gradually fades out all currently playing ambient sounds.
```lua
SoundtrackController:FadeOutAllAmbientSounds(Duration)
```

**Parameters:**
- Duration (number, optional): Fade-Out duration in seconds. Default: self.FadeOutDuration.

**Returns:**
- Table of TweenService tween objects.

## SetAmbientVolume(Volume, TweenDuration)
Sets the volume level for all ambient sounds.
```lua
SoundController:SetAmbientVolume(0.7, 2) -- Set ambient volume to 70% over 2 seconds.
```
**Parameters:**
- Volume (number): Volume level between 0 and 1.
- TweenDuration (number, optional): Duration to tween to the new volume.

# Audio Zones

# CreateAudioZone(ZoneInfo)
Creates a new audio zone with specified properties.

```lua
function SoundtrackController:CreateAudioZone(ZoneInfo)
```

**Parameters:**
- ZoneInfo (table): Zone configuration with the following properties:
- Id (string, required): Unique identifier for the zone.
- Region (Instance, required): Part of region defining the zone's boundaries.
- Priority (number): Zone priority for overlapping zones (higher wins). Default: 1.
- Music (string): SoundId or playlist name to play in this zone.
- MusicOptions (table): Options for zone music.
- TransitionDuration (number): Time to transition audio when entering/exiting zone. Default: self.ZoneTransitionDuration.
- IsPlaylist (boolean): Whether the music value references a playlist. Default: false.
- PlaylistStartIndex (number): Starting track index if using a playlist. Default: 1.
- IsDefault (boolean): If true, sets this as the default zone.

**Returns:**
- The created zone object.

## RemoveAudioZone
Removes an audio zone from the controller.
```lua
function SoundtrackController:RemoveAudioZone(ZoneId)
```

**Parameters:**
- ZoneId (string): The ID of the zone to remove.

## StartZoneTracking
Begins tracking a player's position to determine which audio zones they are in.

```lua
function SoundtrackController:StartZoneTracking(Player)
```

**Parameters:**
- Player (Player): The player to track.

## StopZoneTracking
Stops tracking player positions and disables all audio zones.
```lua
SoundtrackController:StopZoneTracking()
```

## SwitchToZone
Manually switches to a specific audio zone.
```lua
function SoundtrackController:SwitchToZone(ZoneId)
```

**Parameters:**
- ZoneId (string): The ID of the zone to switch to.

## EnterZone
Activates a zone's audio configuration. Usually called automatically by zone tracking.

```lua
function SoundtrackController:EnterZone(ZoneId)
```
**Parameters:**
- ZoneId (string): The ID of the zone to enter.

## ExitZone
Deactivates a zone's audio configuration. Usually called automatically by zone tracking.
```lua
function SoundtrackController:ExitZone(ZoneId)
```

**Parameters:**
- ZoneId (string): The ID of the zone to exit.

# Sound Effects
## PlaySFX(SoundId, Options)
Plays a sound effect with specified options.

```lua
local JumpSound = SoundSystem:PlaySFX("rbxassetid://6666666666", {
    Volume = 0.6,
    PlaybackSpeed = 1.1
})
```
**Parameters:**
SoundId (string): The Roblox asset ID of the sound effect
Options (table, optional):
- Volume (number): Volume level, defaults to SoundController's SFX volume
- PlaybackSpeed (number): Playback speed multiplier

**Returns:**
- The sound instance that was created or reused from cache.

# StopAllSFX()
Stops all currently playing sound effects.
```lua
SoundSystem:StopAllSFX()
```
## Volume Control
# Sets the master volume for all sounds.
```lua
SoundSystem:SetMasterVolume(0.5) -- Set to 50% immediately
SoundSystem:SetMasterVolume(0.8, 2) -- Set to 80% over 2 seconds.

**Parameters**
- Volume (number): Volume level between 0 and 1
- TweenDuration (number, optional): Duration of volume transition in seconds.

# SetMusicVolume(Volume, TweenDuration)
Sets the volume for the music group.
```lua
SoundSystem:SetMusicVolume(0.4) -- Set to 40% immediately.
SoundSystem:SetMusicVolume(0.6, 1.5) -- Fade to 60% over 1.5 seconds.
```
**Parameters:**
- Volume (number): Volume level between 0 and 1
- TweenDuration (number, optional): Duration of volume transition in seconds.

# SetSFXVolume(Volume, TweenDuration)
Sets the volume for the sound effects group.
```lua
SoundSystem:SetSFXVolume(0.7) -- Set to 70% immediately.
SoundSystem:SetSFXVolume(0.9, 1) -- Set to 90% over 1 second
```
**Parameters:**
- Volume (number): Volume level between 0 and 1
- TweenDuration (number, optional): Duration of volume transition in seconds.

## Utility Functions
# GetCurrentTrackInfo()
Returns information about the currently playing music track.

```lua
local TrackInfo = SoundSystem:GetCurrentTrackInfo()
print("Now playing track", TrackInfo.TrackIndex, "of playlist", TrackInfo.Playlist)
print("Time Position:", TrackInfo.TimePosition, "/", TrackInfo.TimeLength)
```
**Returns:**
A table containing:
- SoundId (string): Asset ID of the current track
- IsPlaying (boolean): Whether the track is currently playing
- TimePosition (number): Current playback position in seconds
- TimeLength (number): Total length of the track in seconds
- Volume (number): Current volume of the track
- Playlist (string): Name of the current playlist (if any)
- TrackIndex (number): Index in the current playlist (if any)

# Enable()
Enables the SoundController after it has been disabled.

```lua
SoundSystem:Enable()
```

# Disable()
Disables the SoundController, stopping all sounds.
```lua
SoundSystem:Disable()
```

# Cleanup()
Performs a complete cleanup of the SoundController, destroying all created instances.
```lua
SoundSystem:Cleanup()
```

## Events
The SoundtrackController exposes several events that you can connect to:

# OnTrackChanged
Fires when a new music track starts playing.
```lua
SoundSystem.OnTrackChanged.Event:Connect(function(Sound, SoundId)
 print("Now playing:", SoundId)
end)
```

# OnPlaylistEnded
Fires when a playlist finishes playing (only if repeat is set to false).
```lua
SoundSystem.OnPlaylistEnded.Event:Connect(function()
 print("Playlist has ended")
end)
```

# OnVolumeChanged
Fires when any volume setting is changed.
```lua
SoundSystem.OnVolumeChanged:Connect(function(VolumeType, NewValue)
 print(VolumeType, "Volume changed to", NewValue)
end)
```

## Example Usage
```lua
local SoundtrackController = require(game.ReplicatedStorage.SoundtrackController)
local SoundSystem = SoundtrackController.new()

-- Create a playlist for the main menu.
SoundSystem:CreatePlaylist("MainMenu", {
    "rbxassetid://1111111111",
    "rbxassetid://2222222222"
}, {
    Shuffle = false,
    Repeat = true,
    CrossFade = true
})

-- Create a playlist for gameplay
SoundSystem:CreatePlaylist("Gameplay", {
    "rbxassetid://3333333333",
    "rbxassetid://4444444444",
    "rbxassetid://5555555555"
}, {
    Shuffle = true,
    Repeat = true,
    CrossFade = true
})

-- Start with main menu music
SoundSystem:PlayPlaylist("MainMenu")

-- Add sound effects for common actions
local function onPlayerJump()
    SoundSystem:PlaySFX("rbxassetid://6666666666")
end
```
