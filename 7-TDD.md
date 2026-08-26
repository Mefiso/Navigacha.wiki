# Hardware target
Android.
# Code Style
* Variable names: camelCase
* Functions, classes and enum names: PascalCase
* Enum values: SNAKE_CASE

## File layout
Apply the following order recursively. That is, inside one of the listed items, follow the same order as in a file:
```C#
namespace MyNamespace
{
}

void FreeFunc(){}

enum MyEnum
{
    ENUM_VALUE
}

interface IMyInterface
{
}

class MyClass
{
    public publicVariables;
    
    private privateVariables;

    public PublicMethod(){}

    private PrivateMethods(){}
}
```
# Libraries
# Versioning standard
release_number.patch 

Examples: *alpha_1.0*, *v_2.3*
# Unity project
## Structure
To create the levels in a templated manner, we will use prefabs.
There will be a _Combat Controller_ prefab which just contains the corresponding script. There will also be a prefab for the _Grid_ sprite, which will be instantiated for each stage. The _Stage_ will be another prefab that contains a StageMap script and a _Grid_ instance. Then, the _Dungeon_ prefab contains three instances of _Stage_ connected in a one-way direction: the first one configured as an entrance, the second one left as default and the last one configured as an exit. 

Finally, we have the _Template scene_ prefab, which will serve as base for creating new Dungeons. The _Template scene_ contains an instance of _Combat controller_, and instance of _Dungeon_, a Main camera, a Background object and a UI. To make a new Dungeon, instantiate Template scene and add/copy and modify Stages as you see fit.
# Sprites
Format: png. Full-sprite size: 1480x1080.
# Server-client