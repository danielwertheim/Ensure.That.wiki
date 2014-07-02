Semantic versioning is used. See http://semver.org for more info. Basically this means that version format is:
_v[Major].[Minor].[Patch]_ and as long as Major hasn't been bumped, you should be able to update without any breaking API changes.

## v2.0.0 - 2014-07-02
- [Fix]: Now using JetBrains annotation for `NoEnumeration` to get rid of warning about possible multiple enumeration of enumerable.
- [Change/New]: Now supporting e.g. `uint`by changing to having most compares are now against `IComparable<T> where T:struct` as mentioned here: https://github.com/danielwertheim/Ensure.That/issues/8
- [New]: New targets `.Net4+, Silverlight, Windows Phone, WinRT`
- [New]: `Ensure.That(array|collection|string).SizeIs(2)`
- [New]: `Ensure.That(int|decimal|...|).Is(1)`
- [New]: `Ensure.That(int|decimal|...|).IsNot(1)`
- [New]: `Ensure.That(string).IsEqualTo("foo")`
- [New]: `Ensure.That(string).IsNotEqualTo("foo")`
- [New]: You have always been able to chain validation, but for those who want it more readable you can add an `And()`: `Ensure.That(string).IsNotNull().SizeIs(2)` can now also be `Ensure.That(string).IsNotNull().And().SizeIs(2)`