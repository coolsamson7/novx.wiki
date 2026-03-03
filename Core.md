# Core 

The core library provides basic mechanisms that are used by the other packages:
- dependency injection
- aop
- configuration values
- tracing

## Dependency Injection

Dependency is a pattern especially used in large scale applications, in order to increase flexibility, testability and last but mot least the quality and maintainability, by letting a container assemble the different parts of an application - instead or having to write hardwired dependencies - and also taking care of the lifecycle.
In my mind a must for every non-trivial application, especially since the coding and runtime overhead is minimal.

### Registration

In contrast to frameworks that rely on manual registration, this approach relies completely on annotated classes.
Let's look at the different possibilities:

**Class**

Every class annotated with `@injectable` is eligible for injection.

**Example**:

```ts
@injectable()
class Bar {
  const Bar();
}
```

Possible arguments of the annotation are:
- `scope? string` defines the lifecycle of the instance. Supported scopes are "singleton", "request", "environment". The default is `singleton`
- 'eager?: boolean' if `false` - or missing - , the instance will be created on demand, if `true` directly during the initialization of the containers.
- 'module?: string` determines the mapping to modules. 

We will come back to the scopes later.

The constructor can define parameters, as long as they are injectable as well.
```ts
@injectable()
class Foo {
  const Foo(private bar: Bar);
}
```
In this case, the container will construct the objects in the correct order, and call the constructors with the appropriate arguments.
The container will of course detect cycles, in which case an exception is thrown.

### Factory Methods

Every injectable class can define additional methods, that act as factories for additional instances, by annotating methods with `@create()`.

```ts
@injectable()
class Factory {
  @create()
  createBar() : Bar {
    return new Bar();
  }
}
```

The methods can contain any number of injectable arguments.
The `@create()` accept the same arguments as `@injectable`.

### Lifecycle Methods 

It is possible to annotate methods with specific annotations to mark them as callbacks which will be called during construction of the instance. The annotations relate to the lifecycle phases which are:
- inject: methods called after constructor instantiation, that provide additional attributes for construction
- init: called after the inject phase, assuming that the object is now completely initialized
- running: called after all objects have been constructed
- destroyed: called after the container has been destroyed

The annotations are: `@Inject`, `@OnInit`, `@OnRunning`, `@OnDestroyed`.

In case of parent classes, all methods except `OnDestroy` are called from parent to child classes!

All methods can declare any number of injectable parameters.

**Example**:
```Dart
@Injectable()
class Foo{
  const Foo();

  @OnInit()
  void onInit(Environment environment, @Value("foo", defaultValue: 1) int value) {
    ...
  }

  @OnRunning()
  void onRunning(ConfigurationManger manager) {
    ...
  }

  @OnDestroy()
  void onDestroy() {
    ...
  }
}

```

### Parameters

As already mentioned, a couple of methods - including the constructor - can declare any number parameters that are injectable.
These are:
- injectable classes
- the type `Environment`
- annotated parameters that can be resolved.

Currently the annotation `@Value(String key, {Object defaultValue? })` is possible to resolve configuration values. 
Check the corresponding chapter.

### Module

Classes annotated with `@Module` determine which classes will be handled by a container.
The logic is simple: All classes in this library ( or file ) and all sub-libraries will be managed.

An optional parameter `{List<Type>? imports}` can reference other modules recursively.
A module is a regular injectable class, so it can add additional factory methods as well.

**Example**:

```Dart
@Module(imports: [ServiceModule, AuthenticationModule])
class ApplicationModule {
   // create some top-level classes

  @Create()
  ConfigurationManager createConfigurationManager() {
    return ConfigurationManager();
  }

   ...
}
```

