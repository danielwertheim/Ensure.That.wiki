# Support for lambda expressions
After `v0.10.1` the support for passing lambda expressions for evaluation of parameters has been removed. This due to the fact that it has negative impact on performance. If you want it, you can easily add the code below as an extension method.

**Alternative 1**

```csharp
public static Param<T> That<T>(Expression<Func<T>> expression)
{
    var memberExpression = expression.GetRightMostMember();

    return new Param<T>(
        memberExpression.ToPath(),
        expression.Compile().Invoke());
}
```

**Alternative 2**
Please see the pull request from Filip Ekberg: https://github.com/fekberg/Ensure.That/commit/aee92d77fbc07734331e58dddcca29ba626f03da

```csharp
public static Param<T> That<T>(Expression<Func<object, T>> expression, string name = Param.DefaultName)
{
     if (name == Param.DefaultName) {
         var memberExpressionBody = (MemberExpression)expression.Body;
         name = memberExpressionBody.Member.Name;
     }
 
     return new Param<T>(name, expression.Compile().Invoke(null));
}
```

## Utils for Alternative 1 ##
Some util methods for working with the expression.

```csharp
internal static class ExpressionExtensions
{
	internal static string ToPath(this MemberExpression e)
	{
		var path = "";
		var parent = e.Expression as MemberExpression;

		if (parent != null)
			path = parent.ToPath() + ".";

		return path + e.Member.Name;
	}

	internal static MemberExpression GetRightMostMember(this Expression e)
	{
		if (e is LambdaExpression)
			return GetRightMostMember(((LambdaExpression)e).Body);

		if (e is MemberExpression)
			return (MemberExpression)e;

		if (e is MethodCallExpression)
		{
			var callExpression = (MethodCallExpression)e;

			if (callExpression.Object is MethodCallExpression || callExpression.Object is MemberExpression)
				return GetRightMostMember(callExpression.Object);

			var member = callExpression.Arguments.Count > 0 ? callExpression.Arguments[0] : callExpression.Object;
			return GetRightMostMember(member);
		}

		if (e is UnaryExpression)
		{
			var unaryExpression = (UnaryExpression)e;
			return GetRightMostMember(unaryExpression.Operand);
		}

		return null;
	}
}
```