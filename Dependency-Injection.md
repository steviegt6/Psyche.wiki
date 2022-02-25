# Depenedency Injection
Dependency injection is an OOP idea that dictates that, instead of single, large classes which handle lots of logic, the logical workload should instead be split up into "dependencies". These dependencies should be defined by interfaces, where a user implements something such as a function to handle logic. These "dependencies" are then passed to a larger object's constructor (the `new` function in Haxe) for use in the class.

An example of a class utilizing dependency injection would look something like:
```haxe
class MyClass
{
    var myField:IMyInterface;

    public function new(myField:IMyInterface)
    {
        this.myField = myField;
    }

    public function doMyThing()
    {
        var myVar = myField.getMyVar();
        return myField.doMyCalculation(myVar + 10);
    }
}
```

In this example, instead of making `doMyThing` contain hardcoded logic, it does a minimal amount of work. A better example would even offload `myVar + 10` to a customizable dependency! `doMyThing` almost entirely just calls functions defined in `IMyInterface`. This allows anyone to create an instance of `MyClass` with their own implementation of `IMyInterface`, giving them nearly full control of `MyClass`' logic without having to modify `MyClass` itself.

But... let's take this up a notch.

## Dependency Dispatching
_Psyche_ implements an [EventBus-esque](eventbus-system) class called a `DependencyInjector`, which handles retrieving and modifying dependencies.

Please read the aforementioned EventBus article before continuing with this article, as it covers some concepts which will be used here.

### Dependency Listening
You can subscribe to a `DependencyInjector` like so (the syntax and concept is slightly different in comparison to an EventBus):
```haxe
dependencyInjector.listen((context) -> {
    if (context.id.toString() == "psyche:example")
    {
        context.value = new MyCoolerClass(a, b, c);
    }
});
```

In this example, we check whether `context.id` equals `'psyche:example'`. We must call `toString` to compare `id` to a string, as `id` is a custom [`Identifier`](identifier) class used by _Psyche_.

We set `value` to our cooler class in order to use that as the dependency.

**TODO: DOCUMENTATION ON `context` (`DependencyContext`)!**

### Dependency Dispatching
Dispatching is quite simple, albeit messy.
```haxe
var myVar = dependencyInjector.getDependency(new DependencyContext(new Identifier("psyche", "example"), new MyDefaultClass()));
```

In this example, we create a new `DependencyContext`. This context instance has a unique identifier of `'psyche:example'`. We pass in an instance of `MyDefaultClass`, which will be used if `context.value` is `null`. `getDependency` returns `context.value` if it isn't `null`, and returns the default instance otherwise.