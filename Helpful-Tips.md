This page is to act as a knowledge-base of useful tips and tricks that may be unknown to other project contributors.

# Multiple Output Values

If you have a function that you want to have multiple outputs from, you can output multiple values without needing a new type to encapsulate everything within a single return value or the use of something like tuples.

C# and Unity support the use of `out` parameters within method signatures

# Useful MonoBehaviour Functions

Below I have listed several common and useful functions that can be overridden within MonoBehaviour classes along with a brief bit of information about each. Note that all of these methods should have `protected` scope.

| Function | Description |
|----------|-------------|
| Start | Called on the first frame that the object is enabled. This function will only be called once per object per scene load. This will execute before any call to `Update()`. |
| Update | Called every frame when the MonoBehaviour instance is enabled. |
| Awake | Called when the MonoBehaviour instance is first loading in. This is called before `Start()` and executes regardless of if the behavior is enabled. |
| FixedUpdate | An update method called at a fixed frame-rate, generally used for calculations like physics that rely on consistency time intervals between calls. This may occur multiple times per frame. |
| LateUpdate | Called at the end of each frame similarly to `Update()`, but all calls to `Update()` will have already completed for all objects. |
| OnEnable | Called any time that the MonoBeaviour or its owning object becomes enabled. If the object should be subscribed to any delegates or events they should be re-subscribed to here. |
| OnDisable | Called any time that the MonoBeaviour or its owning object becomes disabled. If the object is subscribed to any delegates or events they should be unsubscribed here. |
| OnDestroy | Called when the MonoBehaviour instance or its owning object are destroyed. This is an ideal location for cleanup code. |

For a mush more in-depth description of the life-cycle of a MonoBehaviour instance please see [Unity's Documentation on Event Functions](https://docs.unity3d.com/Manual/ExecutionOrder.html)

# Smooth Update Behaviors

To achieve smooth movements or calculations within `Update()`, you can multiply your values by `Time.deltaTime` which is the time that has passed between frames. This will ensure that your calculations are done based on real-time elapsed instead of frames. Note that behaviors inside of `FixedUpdate()` do not require this type of smoothing due to the fixed time interval between calls.

# `ScriptableObject`s

If you need a collection of data and behaviors that would benefit from existing as a standalone asset in the project that can be repeatedly referenced, you will likely want to use a `ScriptableObject`. Examples of their use cases are creating item assets, creating abilities, creating enemy types, creating settings presets, and creating dialogues among many other things. For more information see the [Unity Documentation](https://docs.unity3d.com/2022.1/Documentation/Manual/class-ScriptableObject.html).

# Editor Only Code

If there is any editor only code mixed in with runtime code, you can strip out the editor code during non-editor builds by using preprocess directives. The needed directive is `#if UNITY_EDITOR`

An example of this can be seen in this `QuitGame` method that handles exiting the game differently depending on if it is running in the editor or not:

```C#
/**
 * Quits the game with the provided exit code and termination message.
 * <param name="exitCode">The exit code of the application. This should be 0 for a successful execution.</param>
 * <param name="message">
 * A status message displayed if the exitCode represents an error. Null messages will be ignored.
 * </param>
 */
public static void QuitGame(int exitCode, string message = null)
{
#if UNITY_EDITOR
    EditorApplication.isPlaying = false;
    if (exitCode != 0)
    {
        if (message == null) Debug.LogWarningFormat("Play in editor exited with code {0}", exitCode);
        else Debug.LogWarningFormat("Play in editor exited with code {0}: {1}", exitCode, message);
    }
    else Debug.Log("Play in editor exited with code 0");
#else
    Application.Quit(exitCode);
#endif
}
```

_**Note: Please see the [note](#a-note-on-code-samples) at the bottom of this page if you would like to use the above code sample in your project.**_

# Coroutines

Coroutines are functions that can be executed over the course of several frames. Any `MonoBehaviour` can call `StartCoroutine` which takes in a function that returns the type `IEnumerator`, which acts as a type of handle for the behavior. `StartCoroutine` will begin execution of the function, which will continue until finished normally or forced to stop by `StopCoroutine` (which takes in the `IEnumerator`) returned by the function earlier.

This is a fairly large topic, so it may be helpful to look through the [Unity Documentation for Coroutines](https://docs.unity3d.com/Manual/Coroutines.html).

As a convenience, it may be helpful to create a wrapper for a `WaitForSeconds` coroutine called `DelayedFunction` which will execute a specified function after a given number of seconds. For simple delayed behaviors, this should be preferred over setting up new coroutines from scratch each time. The following is an example of an implementation of this type of wrapper:

```C#
/**
 * Executes the provided action after the specified delay.
 * <param name="context">The monobehaviour context used to execute the action.</param>
 * <param name="seconds">The number of seconds to wait before performing the action.</param>
 * <param name="action">The action to perform. Simply pass a lambda expression or function pointer that take no arguments.</param>
 * <returns>The coroutine enumerator.</returns>
 */
public static IEnumerator DelayedFunction(MonoBehaviour context, float seconds, Action action)
{
    IEnumerator coroutine = DelayedFunctionImplementation(seconds, action);
    context.StartCoroutine(coroutine);
    return coroutine;
}

/**
 * The underlying implementation used for delayed function calls.
 * <param name="seconds">The number of seconds to wait before performing the action.</param>
 * <param name="action">The action to perform.</param>
 * <returns>The coroutine enumerator.</returns>
 */
private static IEnumerator DelayedFunctionImplementation(float seconds, Action action)
{
    yield return new WaitForSeconds(seconds);
    action();
}
```

_**Note: Please see the [note](#a-note-on-code-samples) at the bottom of this page if you would like to use the above code sample in your project.**_

Some specific types of delays used in Coroutines can be seen [here](https://docs.unity3d.com/Manual/ExecutionOrder.html#Coroutines).

# Ternary Operator `?:`

In cases where you need to choose between two potential values based on a condition, instead of writing a verbose if else statement such as:

```C#
if (someCondition) result = valueA;
else result = valueB;
```

You can instead write that expression in a single line using the ternary (`?:`) operator like so:

```C#
var result = someCondition ? valueA : valueB;
```

The general form of the ternary operator is as follows:

```
condition ? valueA : valueB
```

where the expression evaluates to `valueA` if `condition` is true, or `valueB` if `condition` is false.

While a bit less straightforward to read than if-else statements when you are not familiar with them, this allows for inlining of conditional behavior and can even be nested for multiple conditions.

# Null Conditional Operators `?.` and `?[]`

When accessing a member field, property, or method of an object, we can use `?.` to check if the accessed object is null. The form of this operator is:

```C#
myObject?.someMethod()
```

If `myObject` is valid, the expression will evaluate like normal. If `myValue` is `null`, then the expression evaluates to `null`.

This same type of syntax can also be applied to array access:
```C#
myArray?[index]
```

For more information see the [Microsoft C# Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-operators--and-).

***WARNING: While these operators (`?.` and `?[]`) are very useful for C# types, be careful using this for Unity types such as MonoBehaviours or GameObjects due to some internal implementation details of Unity Objects.***

# Null Coalescing Operator `??` and `??=`

In a similar vein to the ternary operator, C# supports a null-coalescing operator `??` in the form `value ?? otherValue` where the operator checks if `value` is `null` before selecting the value of the expression. If `value` is not `null` then the expression evaluates to `value`, otherwise it evaluates to `otherValue`.

This is the equivalent of `(null == value) ? value : otherValue`.

Similarly, an assignment version of this operator exists `value ??= otherValue` where `value` will only be assigned the value `otherValue` if `value` is `null`. This is equivalent to `if (null == value) value = otherValue;`

***WARNING: While these operators (`??` and `??=`) are very useful for C# types, be careful using this for Unity types such as MonoBehaviours or GameObjects due to some internal implementation details of Unity Objects.***

# Classes Modifiers

The C# language supports a number of useful modifiers for class types that allow you to more closely control the behavior of your class.

## Static Classes

Sometimes you may want to provide a common collection of static functions in your code but do not want them to be associated with an object type that can have instances created. For this purpose, C# supports the `static` modifier on class declarations. This makes it so that the class cannot be instanced and only acts as a container for other `static` behaviors.

Example:

```C#
namespace ProjectName
{
    public static class Utility
    {
        // ...
    }
}
```

## Abstract Classes

Just like Java, you may want an abstract base class to represent functionality and data that is shared across multiple related classes. C# also supports abstract classes (and [methods](#abstract-methods)) in a similar way.

Example:

```C#
namespace ProjectName
{
    public abstract class MyBaseClass
    {
        // ...
    }
}
```

## Sealed Classes

If you have a class that you do _not_ want another class to be able to inherit from, you can add the `sealed` modifier to the class declaration. Note that [static classes](#static-classes) are automatically sealed.

```C#
namespace ProjectName
{
    public sealed class MyFinalizedClass
    {
        // ...
    }
}
```

## Partial Classes

In C#, it is possible to split the declaration of a class into multiple source files. While this is not usable for Unity types like `MonoBehaviour`s and `ScriptableObject`s, it may be useful when defining your code in C#.

```C#
namespace ProjectName
{
    public partial class MyPartialClass
    {
        public int myData;
    }

    public partial class MyPartialClass
    {
        public int myOtherData;

        public void SomeMethod()
        {
            // ...
        }
    }
}
```

For more information see [the Microsoft C# docs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods#partial-classes).

# Method Modifiers

_Coming soon_

# Extension Methods

_Coming soon_

# A Note on Code Samples

You are more than welcome to use any code samples included in this wiki! All I ask is that you credit me (Zachary Harris) as the author somewhere in your code where you added the methods. Otherwise, enjoy the code!

For the static methods provided in this document, I would highly recommend adding a [static class](#static-classes) called something like `Utility` in your project's namespace to provide easy access throughout your code base.