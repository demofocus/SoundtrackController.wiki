# SoundtrackController
A comprehensive object-orientated module for managing game soundtracks and audio.

## Features:

- Background Music Management
- Sound Effect Playback
- Volume Control with Smooth Transitions
- Crossfading between tracks
- Audio zones and ambient sounds
- No repeats of the same song twice in a row

# Usage Examples

## Reference
```lua
local SoundtrackController = require(ReplicatedStorage.SoundtrackController) -- Change with path to module.
local Soundtrack = SoundtrackController.new()
```

## Play background music / standalone tracks
```lua
Soundtrack:PlayMusic("rbxassetid://1234567891", {Volume = 0.5, Loop = true}) -- Loop and Volume options are optional
```
## Create, add to or play playlists
```lua

Soundtrack:CreatePlaylist("PlaylistName", {
 "rbxassetid://1234567890",
 "rbxassetid://1234567891",
 "rbxassetid://1234567892",
}, {
     Shuffle = true,
     Repeat = true,
     CrossFade = true
})

Soundtrack:AddToPlaylist("PlaylistName", "rbxassetid://1234567893")
Soundtrack:PlayPlaylist("PlaylistName")
```

## Set volumes with smooth transitions
```lua
Soundtrack:SetMasterVolume(0.7, 2) -- 2s Fade
Soundtrack:SetMusicVolume(0.5, 1)
Soundtrack:SetSFXVolume(0.9)
```

