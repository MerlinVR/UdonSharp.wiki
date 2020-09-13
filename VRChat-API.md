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
| `Boolean` | isPlayerGrounded() | Returns if the player is on the ground or not |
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
| `Void` | SetPlayerTag(String key, String value) | Sets a value to the key for the player |
| `String` | GetPlayerTag(String key) | Returns the value of the given tag for the player |
| `Void` | ClearPlayerTags() | Clears the tags on the given player |
| `Void` | SetRunSpeed(Float) | Sets the player run speed |
| `Void` | SetWalkSpeed(Float) | Sets the players walk speed |
| `Void` | SetJumpImpulse(Float) | Sets players jump impulse |
| `Void` | SetGravityStrength(Float) | Sets the players gravity |
| `Void`| GetRunSpeed() | Returns the current run speed value |
| `Void`| GetWalkSpeed() | Returns the current walk speed value |
| `Void`| GetJumpImpulse() | Returns the current jump impulse value |
| `Void`| GetGravityStrength() | Returns the current gravity value |
| `Boolean` | isUserInVR() | Returns if the current user is in VR |
| `Void` | UseLegacyLocomotion() | Sets the locomotion to the old system |
| `Void` | UseAttachedStation() | Sits the players down on the station (Requires VRC_Station on the same gameObject) |
| `Void` | SetVelocity([Vector3](https://docs.unity3d.com/2018.4/Documentation/ScriptReference/Vector3.html)) | Sets the players velocity |
| `Vector3` | GetVelocity() | Returns the player velocity |
| `Vector3` | GetPosition() | Returns the player position |
| `Quaternion` | GetRotation() | Returns the player rotation |


# Supported Features

### Synced Variables
These are the variables that are listed as available for syncing accross the network.
| | | Variables | | |
| --- | --- | --- | --- | --- |
| Color | Color32 | Quaternion | Vector2 | Vector3 | 
| Vector4 | bool |  byte | char | double |
| float | int | long | sbyte | short |
| string | uint | ulong | ushort | |