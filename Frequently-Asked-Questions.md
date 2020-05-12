<!--
### <Question>
<Answer>
-->

### Questions
* [Does UdonSharp Support X feature?](#does-udonsharp-support-x-feature)
* [Can I access the player camera?](#can-i-access-the-player-camera)

---

### Does UdonSharp support X feature?
If Udon supports it, then so does UdonSharp.

### Can I access the player camera?
No, you can not access the player's camera. You can, however, get the head position and rotation.

See [VRCPlayerApi.GetTrackingData](https://github.com/Merlin-san/UdonSharp/wiki/vrchat-api#vrchatplayerapi)
 
`Vector3 headPos = localPlayer.GetTrackingData(TrackingData.Head).position`