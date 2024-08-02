Package provides two static classes: _AutoMapperService_ and _AutoMapperConfiguration_. _AutoMapperService_ class is use for mapping objects, AutoMapperConfiguration class is use for creating custom maps. Single map allow to change property value to custom one while mapping objects or allow to map property if AutoMapper can't map it.

_AutoMapperService_ methods takes two generic types, first is base object from witch values will be mapped, second one is object where values will be mapped.

_AutoMapperConfiguration_ class takes two generic types that represent objects for witch custom map will be created or deleted.

## Referring to those classes in code

To refer to AutoMapper's classes you need to add `using AutoMapper;` prefix (Before SimpleAutoMapperSuzyklementy package have to be installed).

```csharp
using AutoMapper; // Reference to AutoMapper assembly
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        // Refering to AutoMapperService static class e.g. use Map method
        AutoMapperService.Map<Class1, Class2>(obj); 
        
        //Refering to AutoMapperConfiguration static class e.g. use ConfigureMap method
        AutoMapperConfiguration<Class1, Class2>.ConfigureMap(expression1, expression2);
    }
}
```