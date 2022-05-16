Below are a collection of best practices that should be followed throughout your code in order to promote clean and optimized code.

# Exposing Fields to the Unity Editor

By default, all public fields of a `MonoBehaviour` or `ScriptableObject` are automatically exposed to the editor inspector as long as its type is supported. This is very convenient, however it presents issues with appropriate access levels for the exposed fields. Generally, the data made available to the inspector should not also be made available for modification and access within other parts of the code base, which will happen if the field is marked as `public`.

To avoid this issue, the best general practice is to instead use the `[SerializeField]` attribute when declaring a private or protected member variable that you want to expose to the inspector, but not the rest of the code base. this can be used as such:

```C#
[SerializeField] private int myValue;
```

This way a designer can still modify the value easily in the editor while protecting proper code encapsulation.

In the event that there exists a public member variable in a class that you do *not* want exposed to the inspector, there also exists a `[HideInInspector]` attribute used in the same way as `[SerializeField]`.

# Properties

One useful feature of C# is the ability to create member properties in addition to member fields. The difference between a property and a member field is that a property is defined using a getter and setter, and has the ability to control the access level of each.

Note that properties are _not_ exposed to the Unity inspector like the way member fields are. If you want something to appear in the inspector, it must be a normal field. You can still expose these fields in your public facing API as a property using the techniques described bellow for exposing other internal fields.

Below are examples of different ways of declaring properties. For each example I will use a `string`, but properties work for any type.

Each example will also use public properties as they are generally the most useful, but properties also work for any access level as long as the access level of the getter and setter are no more permissive than the overall access level.

## Basic automatic property
```C#
public string MyString { get; set; }
```
This property has an automatically generated getter and setter that will share the access level of the property (`public`);

## Custom Getter and Setter Property
```C#
private string myInternalString;

public string MyString {
    get {
        return myInternalString;
    }
    set {
        myInternalString = value;
    }
}
```

Properties allow you to define custom getter and setter functions with custom behavior. Any code can be executed here if needed such as validity checking for the setter. The setter uses a special keyword called `value` which refers to the new value being assigned to the property.

## Public Getter Private Setter
```C#
public string MyString { get; private set; }
```
This version of a property can be read by other objects, but can only be assigned from internally within its owning class.

This can be done with custom getters and setters as well:
```C#
private string myInternalString;

public string MyString {
    get {
        return myInternalString;
    }
    private set {
        myInternalString = value;
    }
}
```

## Private Getter Public Setter
(Interesting design choices if you use this, but it is valid...)
```C#
public string MyString { private get; set; }
```

## Getter Only Property
```C#
public string MyString { get; }
```
or
```C#
private string myInternalString;

public string MyString => myInternalString;
```
or
```C#
private string myInternalString;

public string MyString { get { return myInternalString; } }
```

Note that getter only properties are very useful for exposing a read-only version of private members who are assigned through the inspector using `[SerializeField]`.

# MonoBehaviour.Update()

*AVOID PUTTING CODE IN UPDATE WHENEVER POSSIBLE*

Code executed in `Update()` on `MonoBehaviour` becomes high cost over time due to the high frequency of the operation, so it is best to not use `Update()` unless absolutely necessary. While some code such as smooth movements require frame by frame changes, it is generally best to minimize the amount of work your game does each frame for the best possible performance. Keep in mind:

- If you need something to happen in time based intervals, use coroutines and `yield return WaitForSeconds(seconds);` to wait set amounts of time. For more information, see the [Helpful Tips section on Coroutines](https://github.com/ConficturaStudios/unity-best-practices/wiki/Helpful-Tips#coroutines).
- You should almost never get/find references to a component or object every frame. If you need to reference a component or object, cache the value in a private field during `Start()`, `Awake()`, `OnEnable()`, or some other method not executed every frame. See [Caching References](#caching-references) for more info.
- If you do have to use `Update()` ensure that the minimum amount of logic is being executed each call, usually through the use of if statements and other switches.

# Caching References

To improve performance, it is almost always preferable to store references to components and objects used by a class a single time instead of frequently retrieving the object through methods like `GetComponent<>()`. Instead, a (generally private) member field should be used to store a reference. Whether assigned through the inspector, found and assigned at startup, or provided by some other code calling a method on the object, you should be modifying this value as infrequently as possible and avoiding frequent look-ups.