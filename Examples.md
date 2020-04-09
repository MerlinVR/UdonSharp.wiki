<!--
### <Title>
<Text/Code>
-->

* [Spinning Cube](#spinning-cube)

---

### Spinning Cube
```cs
using UnityEngine;
using UdonSharp;

public class RotatingCubeBehaviour : UdonSharpBehaviour
{
    private void Update()
    {
        transform.Rotate(Vector3.up, 90f * Time.deltaTime);
    }
}
```
