<!--
### <Title>
<Text/Code>
-->
## API
* [NetworkEventTarget](#networkeventtarget)
* [Networking](#networking)
* [SpawnOrientation](#spawnorientation)
* [TrackingData](#trackingdata)
* [TrackingDataType](#trackingdatatype)
* [UdonBehaviour](#udonbehaviour)
* [VRCPlayerApi](#vrcplayerapi)

## Supported Features
* [Synced Variables](#synced-variables)

---
## API

### NetworkEventTarget
`VRC.Udon.Common.Interfaces.NetworkEventTarget`
| Type | Name | Summary |
| --- | --- | --- |
| `Enum` | All  | Everyone in the instance |
| `Enum` | Owner | Owner of the gameObject |


### Networking
`VRC.SDKBase.Networking`
| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | isMaster | Returns if the local player is the instance master |
| `VRCPlayerApi` | LocalPlayer | Returns the current player |
| `Boolean` | IsOwner([VRCPlayerApi](#vrcplayerapi), [gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Returns if the given player is the owner over the GameObject |
| `Boolean` | IsOwner([gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Returns if the local player is the owner of the gameObject |
| `VRCPlayerApi` | GetOwner(gameObject) | Returns the over of the given gameObject |
| `Void` | SetOwner([VRCPlayerApi](#vrcplayerapi), [gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Sets the provided player as the owner of the object |
| `Boolean` | IsObjectReady([gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Returns if the gameObject is ready |
| `Void` | Destroy([gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Destroys the given gameObject |

### SpawnOrientation
`VRC.SDKBase.VRC_SceneDescriptor.SpawnOrientation`
| Type | Name | Summary |
| --- | --- | --- |
| `Enum` | Default  | |
| `Enum` | AlignPlayerWithSpawnPoint | |
| `Enum` | AlignRoomWithSpawnPoint | |

### TrackingData
`VRC.SDKBase.VRCPlayerApi.TrackingData`
| Type | Name | Summary |
| --- | --- | --- |
| `Vector3` | position | |
| `Quaternion` | rotation| |

### TrackingDataType
`VRC.SDKBase.VRCPlayerApi.TrackingDataType`
| Type | Name | Summary |
| --- | --- | --- |
| `Enum` | Head | |
| `Enum` | LeftHand | |
| `Enum` | RightHand | |

### UdonBehaviour
A UdonBehaviour can be fetched with GetComponent.<br>
Currently *do not* support `GetComponent<T>()`
```cs
UdonBehaviour behaviour = (UdonBehaviour)GetComponent(typeof(UdonBehaviour));
```

| Type | Name | Summary |
| --- | --- | --- |
| `void` | SendCustomEvent(String method) | Runs a public method on the behaviour |
| `void` | SendCustomNetworkEvent([NetworkEventTarget](#networkeventtarget), String method) | Runs a public method over the network |
| `var` | GetProgramVariable(String key) | Get a variable from the behaviour |
| `void` | SetProgramVariable(String key, Var value) | Sets a variable on the behaviour |

### VRCPlayerApi
`VRC.SDKBase.VRCPlayerApi`
| Type | Name | Summary |
| --- | --- | --- |
| `Boolean` | isLocal | Returns if the given player is the local or remote |
| `String` | displayName | Returns the players display name |
| `Boolean` | isMaster | Returns if the player is the instance Master |
| `Int32` | playerId | Returns the players instance id |
| `Boolean` | IsPlayerGrounded() | Returns if the player is on the ground or not |
| `Int32` | GetPlayerId(VRCPlayerApi) | Returns the players instance id |
| `VRCPlayerApi` | GetPlayerById(Int32) | Returns the player with the given id |
| `Int32` | GetPlayerCount() | Returns the player count for the instance |
|  | GetPlayers(VRCPlayerApi[]) | Populates the VRCPlayerApi array with current players. See [example](https://github.com/MerlinVR/UdonSharp/wiki/examples#get-players) |
| `Boolean` | isOwner([gameObject](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/GameObject.html)) | Shows if the player is the owner of a gameObject with a UdonBehaviour on it |
| `TrackingData` | GetTrackingData([TrackingDataType](#trackingdatatype)) | Returns the tracking data for the specified type |
| `Vector3` | GetBonePosition([HumanBodyBones](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/HumanBodyBones.html)) | Return position data for the given bone |
| `Quaternion` | GetBoneRotation([HumanBodyBones](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/HumanBodyBones.html)) | Return rotation data for the given bone |
| `Void` | TeleportTo([Vector3](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Vector3.html), [Quaternion](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Quaternion.html)) | Teleports the player to the position with rotation |
| `Void` | TeleportTo([Vector3](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Vector3.html), [Quaternion](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Quaternion.html), [SpawnOrientation](#spawnorientation)) | Teleports the player to the position, rotation, and the spawn orientation |
| `Void` | TeleportTo([Vector3](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Vector3.html), [Quaternion](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Quaternion.html), [SpawnOrientation](#spawnorientation), Boolean lerpOnRemote) | Teleports the player to the position, rotation, the spawn orientation, and if you want to lerp on remote |
| `Void` | EnablePickup(Boolean) | Set if the player can use pickups or not (*Need Testing*) |
| `Void` | SetPlayerTag(String tagName, String tagValue) | Assigns a value to the tag for the player.  Returns null if the tag has not been assigned. |
| `String` | GetPlayerTag(String tagName) | Returns the value of the given tag for the player. Assign a value of null to clear the tag. |
| `Void` | ClearPlayerTags() | Clears the tags on the given player |
| `Void` | SetRunSpeed(Float) | Sets the player run speed |
| `Void` | SetWalkSpeed(Float) | Sets the players walk speed |
| `Void` | SetJumpImpulse(Float) | Sets players jump impulse |
| `Void` | SetGravityStrength(Float) | Sets the players gravity |
| `Void` | SetStrafeSpeed(Float) | Sets the player's strafe speed.  The default strafe speed is 2.0f. |
| `Float`| GetRunSpeed() | Returns the current run speed value |
| `Float`| GetWalkSpeed() | Returns the current walk speed value |
| `Float`| GetJumpImpulse() | Returns the current jump impulse value |
| `Float`| GetGravityStrength() | Returns the current gravity value |
| `Float`| GetStrafeSpeed() | Returns the player's current strafe speed. |
| `Boolean` | IsUserInVR() | Returns if the current user is in VR |
| `Void` | UseLegacyLocomotion() | Sets the locomotion to the old system |
| `Void` | Immobilize(bool immobile) | Prevents user from moving |
| `Void` | UseAttachedStation() | Sits the players down on the station (Requires VRC_Station on the same gameObject) |
| `Void` | SetVelocity([Vector3](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Vector3.html)) | Sets the players velocity |
| `Vector3` | GetVelocity() | Returns the player velocity |
| `Vector3` | GetPosition() | Returns the player position |
| `Quaternion` | GetRotation() | Returns the player rotation |
| `Void` | SetVoiceGain(Float) | Add boost to the Player's voice in decibels, range 0-24 |
| `Void` | SetVoiceDistanceNear(Float) | The near radius, in meters, where volume begins to fall off. It is strongly recommended to leave the Near value at zero for realism and effective spatialization for user voices. In Meters, Range 0 - 1,000,000 |
| `Void` | SetVoiceDistanceFar(Float) | This sets the end of the range for hearing the user's voice. Default is 25 meters. You can lower this to make another player's voice not travel as far, all the way to 0 to effectively 'mute' the player. In Meters, Range is 0 - 1,000,000 |
| `Void` | SetVoiceVolumetricRadius(Float) | A player's voice is normally simulated to be a point source, however changing this value allows the source to appear to come from a larger area. Keep this at zero unless you know what you're doing. In Meters, Range is 0 -1,000. Default 0 |
| `Void` | SetVoiceLowpass(Bool) | When a voice is some distance off, it is passed through a low-pass filter to help with understanding noisy worlds. You can disable this if you want to skip this filter. For example, if you intend for a player to use their voice channel to play a high-quality DJ mix, turning this filter off is advisable. |
| `Void` | SetAvatarAudioGain(Float) | Set the Maximum Gain allowed on Avatar Audio. Default is 10. In Decibels, Range 0-10 |
| `Void` | SetAvatarAudioNearRadius(Float) | This sets the maximum start of the range for hearing the avatar's audio. Default is 40 meters. You can lower this to make another player's avatar not travel as far, all the way to 0 to effectively 'mute' the player. Note that this is compared to the audio source's minDistance, and the smaller value is used. |
| `Void` | SetAvatarAudioFarRadius(Float) | This sets the maximum end of the range for hearing the avatar's audio. Default is 40 meters. You can lower this to make another player's avatar not travel as far, all the way to 0 to effectively 'mute' the player. Note that this is compared to the audio source's maxDistance, and the smaller value is used. |
| `Void` | SetAvatarAudioVolumetricRadius(Float) | An avatar's audio source is normally simulated to be a point source, however changing this value allows the source to appear to come from a larger area. This should be used carefully, and is mainly for distant audio sources that need to sound "large" as you move past them. Default is 40 |
| `Void` | SetAvatarAudioForceSpatial(Bool) | If this is on, then Spatialization is enabled for avatar audio sources, and the spatialBlend is set to 1. Enabling this prevents avatars from using 2D audio. |
| `Void` | SetAvatarAudioCustomCurve(Bool) | This sets whether avatar audio sources can use a pre-configured custom curve.  |


# Supported Features

### Synced Variables
These are the variables that are listed as available for syncing across the network. Note that partial support exists for byte, sbyte, short, ushort, and ulong, but are currently bugged and may not give you the results you expect.
| | | Variables | | |
| --- | --- | --- | --- | --- |
| Color | Color32 | Quaternion | Vector2 | Vector3 | 
| Vector4 | bool | char | double | float |
| int | long | string | uint | |