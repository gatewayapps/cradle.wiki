This page contains information about defining a cradle spec.

## Defining Properties
- Cradle can accept common data types. So if you want to define a string, you'd describe the property as `propertyName: string`
- Cradle can accept nullable properties. Just add a `?` to the end of the data type and the property is now nullable
- Cradle can accept default values. After the data type, just add `default(value)` where `value` is your default.
- At the moment, enumerations have to be defined inline. In order to do so, the pattern is `dataType allow(value1, value2, ...)`

## Model References
Referencing an entity within another Cradle entity is easy. Just make sure you've defined the other entity and then: 
```
    propertyName:
        modelRef: AnotherEntity
```
In the same manner, if the property needs to be an array of entities:
```
    propertyName:
        isArray: true
        modelRef: AnotherEntity
```
References could be defined as such:
```
EntityB:
    properties:
        primaryKey: integer primary auto(1,1)
ReferenceEntity:
    properties:
        id1: integer
        id2: integer
    references:
        EntityB: single of EntityB on primaryKey
Entity:
    properties:
        propertyA:
        ...
    references:
        propertyB: single of EntityB on primaryKey # this says "add a reference to EntityB using primaryKey"
        propertyC: multiple of EntityB via ReferenceEntity # this says "add a n to n reference of EntityB by cross referencing through ReferenceEntity"
```

Cradle supports the following syntax for defining References:
- `single of Entity on key`: from the Model, creates a reference to Entity on a particular key
- `single[?] of Entity`: from the model, creates a reference to Entity and returns the primary key properties from Entity
- `multiple of Entity via ReferenceEntity`: from the Model, creates a many-to-many reference from Entity via a cross reference table(ReferenceEntity)
- `multiple[?] of Entity`: from the Model, creates a reference to Entity and returns an array of the primary key properties from Entity


## Metadata
Metadata can be added to any entity by using the `meta` syntax. Any data you may need but doesn't need to be a property can be added here:
```
Entity:
  meta:
    tableName: theTableName
    someOtherThing: 1234AbCDe
```