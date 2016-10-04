<font color="maroon">_NOTE: This page is still being written_</font>

<font color="red">_DISCLAIMER: This documentation refers to milestone Boda, which is currently in early stages of development. Some or all of the features mentioned here may not yet exist, or be unstable._</font>

N-tier architecture view 
====

[[https://github.com/felix-b/NWheels/wiki/images/architecture/3tier.png|alt=N-tier architecture]]

In general, NWheels-based applications follow the N-tier architecture:

- Databases (data tier)
- Microservices (business tier)
- User interaction engines (presentation tier)

## Databases

Applications can work with zero or more database instances and schemas. It is possible to combine databases of different vendors and technologies (relational, No-SQL, event-oriented). 

This is not limited to full-fledged database servers like MS SQL Server or Mongo DB; it may also include lightweight in-process engines like LiteDB and SQLite. Even a flat set of disk files can be adapted to serve a database. 

By default, application code is not exposed to specifics of any concrete database technology. Instead, application code works with an application framework that covers data retrieval and persistence (e.g., DDD framework).

As discussed in [[Doing one thing well|architecture-doing-one-thing-well], application frameworks that cover data retrieval and persistence, have ports for adapters to concrete database engines. The adapters are packaged in the form of pluggable _technology stack_ modules (the concept of _modules_ is explained in [[Micro-service anatomy|architecture-microservice-anatomy]]).

For many good architectural reasons, it is best that the only clients of the databases will be the business tier microservices.  

## Microservices

[Microservices](https://en.wikipedia.org/wiki/Microservices) are the heart of the application, as they constitute its business tier. They are responsible for:

- retrieval and persistence of data in the databases
- execution of the business logic
- consumption and publishing of events
- availability of communication endpoints and backend APIs.

An application (more precisely, its business tier) comprises one or more microservices. Since microservices usually relate to business capabilities, the exact set of microservices is an application-specific decision. It is possible to have a monolith business tier, which is a special case of having only one microservice.

Microservices can run in two modes:

- **Daemon**: microservice is started by deployment/provisioning infrastructure, and runs until it is requested to stop. It will open communication endpoints and subscribe to incoming events of interest. 
- **Batch**: microservice is invoked from command line. It will perform requested operation, or a script of operations, and exit. It will not open communication endpoints and won't subscribe to future events. If specified, the microservice will process queued events and communication messages received by the moment of invocation.  

Each microservice has one or more instances. The instances can be either explicitly named, or just ordinarily numbered. When running in daemon mode, an instance runs in one or more replicas. 

_Instances_ and _Replicas_ are explained in detail in [[Scalability and availability|architecture-scalability-and-availability]]. In few words, multiple instances of a microservice are either for load balancing, or for map/reduce partitioning, or for different per-instance configurations or connections to different external services; multiple replicas of one microservice instance are for resilience of its in-memory state; when an instance runs in multiple replicas, at most one of the replicas is primary at any moment of time; the rest of the replicas are backups, ready to take over in the case of primary's failure.     

The replicas are always ordinarily numbered. A replica of a microservice instance corresponds to an operating system process. Typically, one process hosts a single replica of a single instance of a single microservice. As a performance optimization, replicas of multiple micro-services can be hosted in one process, for example in order to avoid inter-process communication during processing of a request. 

In FaaS (Function-As-A-Service) deployments, multiple microservices can share processes, rendering service boundaries as a purely logical construct. Multiple replicas are not applicable to FaaS deployments, because FaaS assumes no in-memory state.

## User interaction engines

User interaction engine executes user interface according to _UIDL (User Interface Definition Language)_ specification of a client app.   

As opposed to **Application**, which means the whole enterprise application as a software system, a **client app** (or simply **app**) means a thin program in the presentation tier, whose responsibility is interaction with the end user, and delegation of the rest to the business tier. 

Client apps can run on any presentation platform, for which implementation of the UI engine exist. This includes (but is not limited to): SPA (Single-Page Application) in web browser, desktop GUI applications on Windows/Linux/OS X, native mobile apps on Android/iOS/Windows Phone, as well as on less common kinds of platforms, like Smart TV and IVR (Interactive Voice Response).     

The UIDL specification is explained in detail in the [[User interface|architecture-user-interface]] page. In a few words, this is a conceptual level, technology-agnostic specification, which is powerful enough to capture application-specific UI structures, behaviors, and user workflows, as well as bindings to data and business capabilities of the application. 

And the last but not least: on visual presentation platforms, UIDL apps can have stunning and unique-looking GUIs, which look and behave natively to the platform they execute on. This is possible because UIDL refrains from specifying any visual aspects of the user interface, and that is for reason. One-size-fits-all approach clearly fails when applied to different GUI platforms, and not all UI platforms are at all visual (for example, IVR platforms use phone keypad as the input, and voice as the output). 

Instead, the visual aspects are captured in pluggable UI themes. The themes are specialized to concrete UI engines, so their technical structure depends on concrete engine implementation. Sets of tweakable stock themes will be available in the Marketplace, for every supported UI engine. In addition,  it will be possible to modify stock themes, or to develop entire custom themes.

An enterprise application can have multiple client apps. Though the same UIDL specification (a UIDL app) can run on different presentation platforms, often there will be specialized UIDL apps for different kinds of platforms. For example, desktop PC apps and web apps intended to be accessed from a PC, will usually include more elaborate user workflows and expose more business functions, compared to mobile apps and to IVR.    

The UIDL specifications of client apps are authored in C# (or other .NET language), using UIDL framework API, and are integral part of the application codebase. In fact, each UIDL app belongs to a microservice. When a UIDL specification executes, its calls to UIDL API compose a UIDL document object, being built behind the scenes. Depending on UI engine implementation, the UIDL document can either be built into client-side deployment, or be downloaded from a backend API endpoint provided by the microservice. 

## Backend APIs  

The purpose of backend API endpoints is to allow client apps and external systems query data and request business functions from microservices in the business tier. Backend API endpoints are subset of communication endpoints. Communication endpoints are explained in detail in the [[Communication endpoints|architecture-communication-endpoints]] page.  

The communication protocols of the endpoints may vary greatly. Those may be (including but not limited to) HTTP, Web Sockets, or connections to messaging middleware. In fact, a protocol is a pluggable component of an endpoint (in compliance with the ABC pattern). For the purpose of interoperability, protocols for well-established standards will be supported, e.g. OData. 

Backend APIs for UIDL apps are provided automatically, with no application-specific code involved. According to bindings specified in the UIDL spec, UI engines access those endpoints to request data and business functions, or to query completion status of previous requests.

The protocols of UIDL app endpoints may vary dedending on the deployment. Most often, the endpoints will use REST-style protocol over HTTP for most of the operations. In the cases real-time updates are required on the client-side, an additional Web Sockets endpoint will be automatically provided. The exact set of messages exchanged under the protocols may vary depending on the choice of application framework and the concrete application models.  

A special case of microservices embedded inside a fat client app, is supported for PC desktop presentation platforms. In a fat client, all or some of microservices reside together, embedded in-process with the UI engine. Communication with backend APIs of embedded microservices is translated into in-memory object invocations. The databases can reside locally with the fat client deployment, or be accessed remotely. Such architecture may make sense for peer-to-peer applications.

## Why user interaction engines

The impact of user interface implementation on outcome of enterprise application projects is often underestimated. Yes, UI makes no sense if the business logic is not working, but it is also true the other way around. Bad UI can overcome competitive advantages gained from capabilities of the business tier. If back office users have no choice but to work with whatever software their organization decides to purchase, this is not the same with the end users, which may be turned off by bad user experience.
