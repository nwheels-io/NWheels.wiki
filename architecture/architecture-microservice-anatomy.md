<font color="maroon">_NOTE: This page is still being written_</font>

<font color="red">_DISCLAIMER: This documentation refers to milestone Boda, which is currently in early stages of development. Some or all of the features mentioned here may not yet exist, or be unstable._</font>

Microservice anatomy
====

## Capsules

_Capsules_ are the runnable units of microservices. 

**Capsule** is a logical construct, which allows using unified terminology and common implementation of microservice hosts, regardless of their run mode (batch vs. daemon), deployment (server side vs. fat client), and process mapping (process dedicated to a single unit vs. process shared by multiple units). 

One capsule hosts one replica of one instance of one microservice. Instances of batch microservices are said to run each as a single replica, for the sake of common terminology.

Basically, a capsule consists of a DI container, a loader, and a list of modules. 

- **Loader** is responsible for loading and initializing modules in the defined order (explained in detail later on this page).
- **DI container** is the place where modules contribute their components and lookup other components they depend on.
- **Modules** plug in new functionality, or override functionality plugged in by far, by contributing their components to the DI container.  

On the figure below: a process shared by two microservice capsules.

[[https://github.com/felix-b/NWheels/wiki/images/architecture/capsules.png|alt=Microservice capsules]]

## Modules

A capsule has no knowledge of what functionality it is going to provide. The functionality of a microservice is completely determined by the list of modules loaded into the capsule. It is also possible to have different list of modules for different instances of a microservice.  

A **module** represents a pluggable, logically complete piece of functionality, an infrastructural or a business capability, or a set of closely related capabilities. A module is usually a class library, or a set of class libraries. 

## Components

The modules are plugged in by contributing one or more of their components to DI container of the capsule, as shown in the figure below:

[[https://github.com/felix-b/NWheels/wiki/images/architecture/contributed-module-components.png|alt=Modules and contributed components]]

Components are classes, but not every class is component - only those that represent a more-or-less significant unit of functionality, or a polymorphic strategy.

Conceptually, components can be classified as _policies_, _dependencies_, or a combination of both. While **dependencies** are just regular components, on which other components depend in order to fulfil their responsibilities, **policies** need to be explained in more detail.

### Policies

A policy component is a class, which has _policy-mechanism relation_ with one or more frameworks, where frameworks are the mechanism. The combination of a policy component applied on top of a framework mechanism provides a working piece of functionality.

#### Conventions

Frameworks define conventions for their policy components, in order to be able to pick them from DI container and communicate with them. The conventions include (but are not limited to): implementing or inheriting framework-defined base types, applying framework-defined attributes, and naming. 

Often, multiple alternative conventions exist, which result in the same semantics, so that an application can choose style of convention that fits best (e.g., applying attributes vs. naming convention).

#### Code generation

Depending on the framework and its conventions, policy components can be concrete classes, partially implemented abstractions, or pure abstractions, i.e. interfaces. According to conventions, a framework can implement abstract members, decorate existing members with additional aspects, and implement additional infrastructural interfaces. This process is called _late compilation_. [TODO: provide link to late compilation page]().

#### Example of policy component

_Diagnostics framework_ defines a convention of _logger_. A logger is an interface, which (among the other features we leave out here to keep our example simple) declares a method for every log message. The methods can have parameters for the log messages they represent. When a method is invoked, it sends a log message after its name, with parameters included, to subscribed logging targets. 

Such formalized approach to logging greatly simplifies log analysis and metric collection. 

Application modules declare loggers according to their needs, and contribute them to DI container. Contributed logger interfaces are then picked up by the Diagnostics framework, and automatically implemented by conventions. 

Next, application code obtains implemented loggers by their interfaces, through dependency injection. Calls made on the logger objects result in log messages being actually written to logging targets. 

An example logger component is listed below:

```csharp
public interface IAccountTransactionLogger
{
    void InfoFundsWithdrawn(string accountId, decimal amount, decimal newBalance);
    void ErrorFundsInsufficient(string accountId, decimal amount, decimal currentBalance);
}
```
The same logger declared according to an alternative convention:

```csharp
[Diagnostics.Logger]
public interface IAccountTransactionLogger
{
    [Diagnostics.Info]
    void FundsWithdrawn(string accountId, decimal amount, decimal newBalance);
    [Diagnostics.Error]
    void FundsInsufficient(string accountId, decimal amount, decimal currentBalance);
}
```

## Module loader

A module contributes its components by registering them in the DI container of the capsule. This happens in a _module loader_, which is a class that implements ```IModuleLoader``` interface. A module should have exactly one module loader class.

Module loaders can apply logic and read configuration in order to determine whether and what concrete type of a component should be contributed. 

However, if not special logic applies, components can be discovered automatically, which reduces the burden and the chance of forgetting to contribute a newly written component. 

The automatic discovery mechanism is an infrastructural implementation of ```IModuleLoader```. To enable automatic discovery in a module, the module should contain an empty module loader class which inherits ```AutoDiscoveringModuleLoader```. Frameworks need to declare their discovery conventions in order to enable automatic discovery for their policy components.  

More details can be found in [[Application composition|feature-explorer-kernel-application-composition]].

## Feature loaders

Sometimes modules are big and contain multiple functionalities. In such case, a module doesn't has to be a monolith. It can be divided into features. When an application includes a module in a microservice, it is possible to specify what features from the module are included.

Feature loaders are components that must be contributed by module loader. They can also be automatically discovered.

Feature loaders work by the same principle as module loaders. Feature loader classes must implement ```IFeatureLoader``` interface, and ```AutoDiscoveringFeatureLoader``` class exists for automatic discovery of feature components. Note that automatic discovery of feature components is scoped to namespace of feature loader and its sub-namespaces.

More details can be found in [[Application composition|feature-explorer-kernel-application-composition]].

## Component lookup

Traditionally, the components are looked up by _services_ they implement, that is, interfaces or base classes. A component can be registered for multiple services.

Each service is applied one of three lookup styles, which determine _lookup_ and _override_ behavior of the DI container in regards to the service. Override behavior applies when a module registers a component for a service, then another module loaded later in order, registers a different component for the same service. 

- **Single** lookup: one component is returned from container. If multiple components were registered, rules of precedence are applied.
- **Set** lookup: a collection is returned, containing all of the components registered for the service, in no specific order.
- **Pipeline** lookup: a collection is returned, containing all of the components registered for the service, according to the ordering requests (e.g. being the first or the last one) applied to component registrations.

More details on the lookup styles and override behaviors can be found in [[Application composition|feature-explorer-kernel-application-composition]].
