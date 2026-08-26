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
# Sprites
Format: png. Full-sprite size: 1480x1080.
# Server-client