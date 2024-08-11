_AutoMapperService_ is a static class that provides 4 methods to map properties values between objects. Such as `Map`, `TryMap`, `MapWithValueObjects` and `TryMapWithValueObjects`. Properties are mapping base on its names, when names are the same properties will be mapped if it is possible. Each method takes 2 generic types, that represent types of mapping objects, first one is a base (original) type and second is target type. Also every method takes 1 parameter that is object witch will be mapped.



## Map Method

```
Map<TOriginal, TTarget>(TOriginal originalObject)
```

Map _originalObject_ to _TTarget_ type object.

### Example

```csharp
var example = new Example() // creating instance of base class
{
    Id = 1,
    Name = "Test",
    Description = "Test Description",
    SecureData = "Secured Data"
};

var exampleDto = AutoMapperService.Map<Example, ExampleDto>(example);
```

## MapWithValueObjects Method

```
MapWithValueObjects<TOriginal, TTarget>(TOriginal originalObject)
```

Map _originalObject_ to _TTarget_ type object, but it considers different mapping for properties that are Value Object (type that has another property) and has only one property inside. Method will get this property inside and try map it if it possible.

### Example

```csharp
public class ExampleWithValueObject
{
    public int Id { get; set; }
    public TestValueObject ValueObject { get; set; }
}
```
```csharp
public class ExampleWithValueObjectDto
{
    public float Id { get; set; }
    public string ValueObject { get; set; }
}
```
```csharp
var example = new ExampleWithValueObject()
{
    Id = 2,
    ValueObject = new TestValueObject("Test")
};

var exampleDto = AutoMapperService.MapWithValueObjects<ExampleWithValueObject, ExampleWithValueObjectDto>(example);
```

Program map `example.ValueObject.Value` -> `exampleDto.ValueObject` instead of `example.ValueObject` -> `exampleDto.ValueObject` like in _Map_ method.


***


Methods with `Try` prefix work the same, but they cannot throw exception and if something went wrong it will return empty object.