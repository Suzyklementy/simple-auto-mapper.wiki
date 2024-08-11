Package provides a way to creating a custom configuration, it means AutoMapper allows to create custom maps that defines how property should be mapped. This class takes 2 generic parameters that represented for which types custom maps will be created or deleted.

Using _AutoMapperConfiguration_ class custom maps can be created.

## Creating Custom Map

After refferring to _AutoMapperConfiguration_ class, you can use `ConfigureMap` method witch takes 2 parameters. First one is an expression when you define which property will be mapping, second parameter represent what value will the property get. 

### 1st Example

```csharp
AutoMapperConfiguration<Example, ExampleDto>.ConfigureMap(x => x.Name, x => x.SecureData);
```

In this example we are creating map for _Name_ property from `ExampleDto` and we set its value to _SecureData_ from `Example`

```csharp
var exampleDto = AutoMapperService.Map<Example, ExampleDto>(example);

Console.WriteLine($"Name: {exampleDto.Name}"); // output: Name: {value of example.SecureData}
```

After creating cutom maps and then after mapping, _Name_ property will get value from _example.SecureData_.

### 2nd Example

In second parameter you have an access to first generic type (in 1st Example for `Example`) from which you can get value but also value can be static like here:

```csharp
AutoMapperConfiguration<Example, ExampleDto>.ConfigureMap(x => x.Name, x => "Not specified");
```

## Deleting Custom Map

To delete custom map you can use `DeleteMap` method that takes one parameter which is expression that define property for which custom map is. Program will find this map and delete basic on _AutoMapperConfiguration_'s generics types and property from expression.

## Example

```csharp
AutoMapperConfiguration<Example, ExampleDto>.DeleteMap(x => x.Name); // it will delete both maps from previous examples
```

Important to know that every property from any class can only has one custom map at once. if we will be trying to create second map for the same property prevouis one will be just deleted automaticly.