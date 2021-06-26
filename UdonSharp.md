* [Attributes](#attributes)

---

# Attributes
All supported attributes in UdonSharp
| |Attribute| |
| --- | --- | --- |
|[Header](https://docs.unity3d.com/ScriptReference/HeaderAttribute.html)|[HideInInspector](https://docs.unity3d.com/ScriptReference/HideInInspector.html)|[NonSerialized](https://docs.microsoft.com/dotnet/api/system.nonserializedattribute)|
|[SerializeField](https://docs.unity3d.com/ScriptReference/SerializeField.html)|[Space](https://docs.unity3d.com/ScriptReference/SpaceAttribute.html)|[Tooltip](https://docs.unity3d.com/ScriptReference/TooltipAttribute.html)|
|[ColorUsage](https://docs.unity3d.com/ScriptReference/ColorUsageAttribute.html)|[GradientUsage](https://docs.unity3d.com/ScriptReference/GradientUsageAttribute.html)|[TextArea](https://docs.unity3d.com/ScriptReference/TextAreaAttribute.html)|
|[UdonSynced](#udonsynced)|[DefaultExecutionOrder](#defaultexecutionorder)|[UdonBehaviourSyncMode](#udonbehavioursyncmode)|


## UdonSynced
`[UdonSynced]` / `[UdonSynced(UdonSyncMode)]`

*See [Synced Variables](https://github.com/Merlin-san/UdonSharp/wiki/vrchat-api#synced-variables) for variables that can be synced.*

### Example
```cs
public class Example : UdonSharpBehaviour 
{
    [UdonSynced]
    public bool synchronizedBoolean;

    [UdonSynced(UdonSyncMode.Linear)]
    // This float will be linearly interpolated
    public float synchronizedFloat;
}
```

### UdonSyncMode
`UdonSharp.UdonSyncMode`

| Name | Summary |
| --- | --- |
| NotSynced | |
| None | No interpolation |
| Linear | Lerp |
| Smooth | *Some kind of smoothed syncing* |

## UdonBehaviourSyncMode
`[UdonBehaviourSyncMode]` / `[UdonBehaviourSyncMode(BehaviourSyncMode)]`

Enforces a chosen sync mode and performs additional validation on synced variables where appropriate.

### Example
```cs
[UdonBehaviourSyncMode(BehaviourSyncMode.Manual)]
public class Example : UdonSharpBehaviour 
{ 
}
```

### BehaviourSyncMode
`UdonSharp.BehaviourSyncMode`

| Name | Summary |
| --- | --- |
| Any | Nothing is enforced and the behaviours can be set to either sync type by the user. This is the default when no attribute is specified. |
| Continuous | Synced variables will be updated automatically at a very frequent rate, but may not always reliably update to save bandwidth. |
| Manual | Synced variables are updated manually by the user less frequently, but ensures that updates are reliable when requested. |

## DefaultExecutionOrder

Specifies the order that Update, LateUpdate, and FixedUpdate happen in relative to other UdonSharpBehaviours with an int. All behaviours are at 0 by default, the lower the int, the earlier their update happens. The int can be negative.

### Example
```cs
[DefaultExecutionOrder(0)]
public class Example : UdonSharpBehaviour 
{ 
}
```