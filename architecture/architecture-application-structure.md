
Application structure
====

## N-Tier architecture

In general, NWheels-based applications follow the N-tier architecture:

- Databases (data tier)
- Micro-services (business tier)
- User interaction engines (presentation tier)

## Databases

Applications can work with zero or more database instances and schemas. It is possible to combine databases of different vendors and technologies (relational, No-SQL, event-oriented). 

This is not limited to full-fledged database servers like MS SQL Server or Mongo DB; it may also include lightweight in-process engines like LiteDB and SQLite. Even a flat set of disk files can be adapted to serve a database. 

As discussed in [[Doing one thing well|architecture-doing-one-thing-well], adapters to concrete database engines are packaged as pluggable _technology stack_ modules (the concept of _modules_ is explained later in this page).

## Micro-services

Micro-services are the heart of the application. They are responsible for execution of business logic and availability of communication endpoints and backend APIs.

An application comprises one or more micro-services. Each micro-service has one or more instances, and each instance runs in one or more replicas.

_Instances_ and _Replicas_ are explained in detail in [[Scalability and availability|architecture-scalability-and-availability]] page). In few words, multiple instances of a micro-service are either for load balancing, or for different per-instance configurations or connections to external services; multiple replicas of a micro-service instance are for resilience of in-memory state.   

The instances can be either explicitly named, or just ordinarily numbered. The replicas are always ordinarily numbered. 

A replica of a micro-service instance corresponds to an operating system process. Typically, one process hosts a single replica of a single instance of a single micro-service. 

An exception to this is FaaS (Function-As-A-Service) deployment. In FaaS deployments, multiple instances of multiple micro-services can share one process, rendering service boundaries as a purely logical construct. Replicas are not applicable to FaaS deployments.



Another exception is when in-memory state of a micro-service must survive failures. For example, if a micro-service uses In-Memory Data Grid architecture, then its in-memory state is the master of record (and not the database). In order to guarantee resilience and prevent loss of data, every instance of such micro-service will run in multiple replicas. In such cases, each replica of each micro-service instance 



## User interaction engines

The application is basically divided into the server side and the client side. 

- The server side is where application services and data reside.
- The client side is a user interaction engine runs, typically on user's device such as PC, mobile, TV, etc.   

## Client side

User interaction engine executes user interface according to UIDL (User Interface Definition Language) specification. 

The UIDL specification is authored using UIDL framework API, and is part of the application codebase. Depending on a specific implementation of UI engine, the specification can either be built into client side deployment, or be downloaded from server API endpoint.

## Server side

Typically (except for FaaS - explained later), the server side of the application consists of one or more micro-services. Each micro-service runs in one or more instances. Instances can be either explicitly named, or just numbered. Each instance is represented by a running operating system process.

### Availibility

NWheels guarantees that all specified instances will be up and running.  If an instance process (or the machine it runs on) goes down, another process will be brought up to take over the failed instance. The new process will run on same or different machine.

Sometimes processes accumulate important in-memory state. In order to preserve this state during failures, an instance should run in multiple replicas. 




Additional possibilities are:

- Monolith - this is just a special case of having only one micro-service.  
- FaaS (Function-As-A-Service) architecture - achieved by deploying micro-services in the FaaS mode.



## Orthogonality

The applica



##