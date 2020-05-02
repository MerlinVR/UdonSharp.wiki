* [Attributes](#attributes)

---

# Attributes
All supported attributes in UdonSharp
|Attribute|
| --- |
|[Header](https://docs.unity3d.com/ScriptReference/HeaderAttribute.html)|
|[HideInInspector](https://docs.unity3d.com/ScriptReference/HideInInspector.html)|
|[NonSerialized](https://docs.microsoft.com/dotnet/api/system.nonserializedattribute)|
|[SerializeField](https://docs.unity3d.com/ScriptReference/SerializeField.html)|
|[Space](https://docs.unity3d.com/ScriptReference/SpaceAttribute.html)|
|[Tooltip](https://docs.unity3d.com/ScriptReference/TooltipAttribute.html)|
|[UdonSynced](#udonsynced)


## UdonSynced
`[UdonSynced]` / `[UdonSynced(UdonSyncMode)]`

### UdonSyncMode
`UdonSharp.UdonSyncMode`

| Name | Summary |
| --- | --- |
| NotSynced | |
| None | No interpolation |
| Linear | Lerp |
| Smooth | *Some kind of smoothed syncing* |