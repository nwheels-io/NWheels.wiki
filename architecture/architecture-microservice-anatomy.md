<font color="maroon">NOTE: This page is still being written</font>

<font color="red">DISCLAIMER: This documentation refers to NWheels milestone Boda, which is currently in early stages of development. Some or all of the features mentioned here may not yet exist, or be unstable.</font>

Microservice anatomy
====

## Process and sandbox

The logical unit of microservice hosting is a replica of an instance of a microservice (we'll call it simply _replica_). Technically, replicas are hosted by processes running on the servers (the _host processes_).

As discussed in [[N-tier view|architecture-n-tier-view]], host processes can either be dedicated to a specific replica, or be shared by replicas of different microservice instances. 

For this reason, each replica runs in a sandbox within the host process. The sandbox is just a logical construct. It simply ensures that there are no object instances shared by multiple replicas within the process. 

Sandbox achieves such partitioning by holding a private reference to a dedicated instance of a DI (Dependency Injection) container, which in turn refers to (or is capable of creating) the rest of components and services that belong to the replica. 

> Sandbox approach is also useful for integration testing, when the test code spins up multiple in-process replicas and instances of application microservices.

## Module

A **module** represents a pluggable, logically complete piece of functionality, an infrastructural or a business capability, or a set of closely related capabilities. A module is usually a class library, or a set of class libraries (though it is also possible for one class library to contain multiple modules).

The modules are plugged in by contributing one or more of their components to the sandbox DI container. This is done by including a module loader class, which  implements `IModuleLoader` interface. The simplest way to do that is inherit `AutoModuleLoader`:   

```csharp
    public class MyModuleLoader : AutoModuleLoader 
    { 
        // nothing to do here
        // contributed components will be discovered automatically
    }
```    

If more control is required, one can inherit the ```ModuleLoader``` class instead. Directly implementing ```IModuleLoader``` is not recommended, because base classes shield you from addition of new members to the interfaces.

Modules can be further decomposed into pluggable features. Following a similar concept, features are plugged in by contributing their components to DI container. Features are represented by implementors of ```IFeatureLoader```, with ```AutoFeatureLoader``` and ```FeatureLoader``` serving the base classes to inherit.


    public class ModuleLoader : IModuleLoader
    {
        public void ContributeConfiguration(IConfigurationContributor configuration)
        {
            // contribute a module-specific configuration section
            configuration.Contribute<IMyConfigSection>();
        }
        public void ContributeComponents(DependencyInjector injector, IComponentContributor components)
        {
            // get configured values 
            var myConfig = injector.Get<IMyConfigSection>();
            
            // contribute components based on a configured value
            if (myConfig.UseHighPrecision) 
            {
                components.Contribute<MyHighPrecisionCalculator>();
            }
            else
            {
                components.Contribute<MyStandardPrecisionCalculator>();
            }
        }
    }

As shown in the example ```IModuleLoader``` interface has two methods: 
- ```ContributeConfiguration``` - registers configuration sections 
- ```ContributeComponents``` - registers the rest of components, except the configuration sections.



The two methods are separate because this allows ```RegisterComponents``` perform conditional registrations, based on configuration values, which can be read from configuration sections that were registered in ```RegisterConfiguration```.   

Modules can be further partitioned into pluggable features. With a similar concept, features are plugged in by contributing their components to DI container. Features are represented   


At the very core of the sandbox, there is a bootstrapper. The bootstrapper is invoked once the sandbox starts (which typically happens when the host process starts). The bootstrapper does exactly one thing - it loads a prescribed list of modules and features. 

A **module** is usually a class library, or a set of class libraries,  

The sandbox and the bootstrapper have no knowledge about the functions that the replica is going to perform. This is completely depends on the modules and features loaded into the sandbox. 

The list of modules and features is compiled based on modules specified in    

Each module has a loader class that implements ```IModuleLoader``` interface. Each module loader is invoked in the order  


