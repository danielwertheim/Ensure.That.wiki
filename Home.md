_Ensure.That_ is a simple guard clause project written in C#.

# Install using NuGet
Ensure.That is distributed via NuGet. Either [as a portable library](http://nuget.org/packages/ensure.that) (`for .Net4+, Silverlight, Windows Phone, WinRT`) or as [an includable source package](http://nuget.org/packages/ensure.that.source). The source distribution is convenient if you have a "Common" lib that could hold this type of functionality.

## The Source distribution
When installing the source distribution, you need to locate the `Resource file` under `EnsureThat\Resources`. Look at the properties and provide a value for `Custom tool namespace`. The value should be `EnsureThat.Resources`. After that, open the resx-file and select code generation `public`.

# What or why?
Well, it will give you a somewhat readable interface usable for validating incoming arguments. It will throw `ArgumentException` and provide informative messages for you.

# Examples
## Without parameter name
Will throw `ArgumentNullException` or `ArgumentException` without `ParameterName`.

```c#
public void MyMethod(string myString, int myInt, Guid myGuid)
{
    Ensure.That(myString).IsNotNullOrEmpty();
    Ensure.That(myInt).IsInRange(10, 20);
    Ensure.That(myGuid).IsNotEmpty();
}
```

## Providing parameter name explicitly.
Will work as the first example with the difference of including the parameter name in the exception's _ParameterName _property.

```c#
public void MyMethod(string myString, int myInt, Guid myGuid)
{
    Ensure.That(myString, "myString").IsNotNullOrEmpty();
    Ensure.That(myInt, "myInt").IsInRange(10, 20);
    Ensure.That(myGuid, "myGuid").IsNotEmpty();
}
```

## Using Lambdas
This has been removed after `v0.10.1` but the code to support it as [an extension method could be found here](wiki/support-for-lambda-expressions).

**Note**, that since the value also is extracted via the Lambda there's a compile of it, hence the other overloads have better performance. _I wouldn't use this my self_ just to get rid of magic strings.

```c#
public void MyMethod(string myString, int myInt, Guid myGuid)
{
    Ensure.That(() => myString).IsNotNullOrEmpty();
    Ensure.That(() => myInt).IsInRange(10, 20);
    Ensure.That(() => myGuid).IsNotEmpty();
}
```
## Throwing custom exceptions
Since `v3.0.0` you can do:

```
Ensure.That(value, ParamName)
      .IsNotNull(throws => throws.InvalidOperationException));
```

or

````
Ensure.That(value, ParamName)
      .IsNotNull(throws => throws.Custom(p => new Exception("Ooops"))));
```

## Appending custom message
You can from `v0.10.0` append some more custom exception info, using `WithCustomMessageOf`

```c#
public void MyMethod(string myString, int myInt, Guid myGuid)
{
    Ensure.That(myString, "myString")
        .WithCustomMessageOf(() => "Some more details")
        .IsNotNullOrEmpty();
}
```