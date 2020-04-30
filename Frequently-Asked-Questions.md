<!--
### <Question>
<Answer>
-->

### Questions
* [Does UdonSharp Support X feature?](#does-udonsharp-support-x-feature)

---

### Does UdonSharp support X feature?
If Udon support it, then so does UdonSharp.

### Can I access the player camera?
No, you can not access the players camera. You can however get the head position and rotation.

See [VRCPlayerApi.GetTrackingData](https://github.com/Merlin-san/UdonSharp/wiki/vrchat-api#vrchatplayerapi)
 
`Vector3 headPos = Networking.LocalPlayer.GetTrackingData(VRC.SDKBase.VRCPlayerApi.TrackingData.Head).position`