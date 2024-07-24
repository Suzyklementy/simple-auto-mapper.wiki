Examples of Simple AutoMapper usage.

- [Mapping classes](#Mapping-two-classes)
- [Mapping classes with value objects](#Mapping-classes-with-properties-that-are-value-objects)

# Mapping two classes

Original class:
```csharp
public class Example
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public string SecureData { get; set; }
}
```

DTO of original class:
```csharp
public class ExampleDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
}
```

Usage in code:
```csharp
       var example = new Example() // creating instance of base class
       {
           Id = 1,
           Name = "Test",
           Description = "Test Description",
           SecureData = "Secured Data"
       };

       var exampleDto = AutoMapperService.Map<Example, ExampleDto>(example); // mapping base class to its DTO and return it
```

After refering to static class _AutoMapperService_ and using a _Map_ method you can map class that is provide as a method parameter, This class type is first method generic type whereas, second generic type is type that base class will be mapped into. These two classes must contain public parameterless concructor and they cannot be abstract classes.

Properties are mapping based on its names so, when theirs names and types are the same or theirs types are convertable to each others properties will be map. Properties that are in base class but not in target class will be just ignored, when property is in target class but not in base one, it will take default value (it may be null).

# Mapping classes with properties that are value objects

Base class:
```csharp
public class ExampleWithValueObject
{
    public int Id { get; set; }
    public TestValueObject ValueObject { get; set; }
}
```

DTO:
```csharp
public class ExampleWithValueObjectDto
{
    public float Id { get; set; }
    public string ValueObject { get; set; }
}
```
Usage:
```csharp
var example = new ExampleWithValueObject()
{
    Id = 2,
    ValueObject = new TestValueObject("Test")
};

var exampleDto = AutoMapperService.MapWithValueObjects<ExampleWithValueObject, ExampleWithValueObjectDto>(example);
```

_MapWithValueObjects_ method works similar to _Map_ method but, when property is a value object, its means property type contains another property/ies in itself, method will get this property and map it to target class if types are matching. It work only when value object has only one property in itself. 