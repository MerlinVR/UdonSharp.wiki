* [Attributes](#attributes)

---

# Attributes
All supported attributes in UdonSharp
| |Attribute| |
| --- | --- | --- |
|[Header](https://docs.unity3d.com/ScriptReference/HeaderAttribute.html)|[HideInInspector](https://docs.unity3d.com/ScriptReference/HideInInspector.html)|[NonSerialized](https://docs.microsoft.com/dotnet/api/system.nonserializedattribute)|
|[SerializeField](https://docs.unity3d.com/ScriptReference/SerializeField.html)|[Space](https://docs.unity3d.com/ScriptReference/SpaceAttribute.html)|[Tooltip](https://docs.unity3d.com/ScriptReference/TooltipAttribute.html)|
|[ColorUsage](https://docs.unity3d.com/ScriptReference/ColorUsageAttribute.html)|[GradientUsage](https://docs.unity3d.com/ScriptReference/GradientUsageAttribute.html)|[TextArea](https://docs.unity3d.com/ScriptReference/TextAreaAttribute.html)|
|[UdonSynced](#udonsynced)| [DefaultExecutionOrder](#defaultexecutionorder) | |


## UdonSynced
`[UdonSynced]` / `[UdonSynced(UdonSyncMode)]`

*See [Synced Variables](https://github.com/Merlin-san/UdonSharp/wiki/vrchat-api#synced-variables) for variables that can be synced.*

### UdonSyncMode
`UdonSharp.UdonSyncMode`

| Name | Summary |
| --- | --- |
| NotSynced | |
| None | No interpolation |
| Linear | Lerp |
| Smooth | *Some kind of smoothed syncing* |

## DefaultExecutionOrder

Specifies the order that Update, LateUpdate, and FixedUpdate happen in relative to other UdonSharpBehaviours with an int. All behaviours are at 0 by default, the lower the int, the earlier their update happens. The int can be negative.