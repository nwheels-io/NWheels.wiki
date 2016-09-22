This page provides different views on 


### Table of Contents

- 3-tier architecture
- Orthogonal composition
- Scalability & deployment
- Convention over implementation
- 

## 3-Tier Architecture

An enterprise application built with NWheels follows typical 3-tier architecture, where the tiers are defined as follows:

 - **Presentation** tier
   - is responsible for interaction with user
   - executes user interface models defined by the application  
   - delegates all other functions to application tier through REST API
 - **Application** tier
   - is responsible for execution of processing logic and business rules
   - exposes communication endpoints for UI apps and B2B integrations
 - **Data** tier 
   - is responsible for persistence of application data.

[[https://github.com/felix-b/nwheels/blob/master/Docs/Images/nwheels-architecture-3tier.png|alt=3-tier architecture]]

### Application tier

Application tier is the core part of the system. It consists of one or more processes, running on one or more server machines. The processes are classified by _node_, _instance_, and _replica_, as explained below:

 - **Node** is a type of server process. It is characterized by a set of loaded modules and features, as well as node-specific configuration values. An application always consists of one or more nodes.
 - **Instance** is a specialization of node. While sharing same set of modules and features, different instances of the same node may for example, target different partitions of data, or expose different endpoints, or be connected to different external systems, or just balance the load. Instances can also override configuration values, which they inherit from their node. A node always has one or more instances.
 - **Replica** is at the leaf level of the hierarchy. It represents a running process in host operating system. 
   - Each instance has one or more replicas. Multiple replicas of the same instance all provide identical functionality, and act as a fail-over cluster with active/passive redundancy. 
   - At any given moment, only one replica of the same instance can be active and actually execute processing. The rest of replicas are in standby mode, ready to take over as soon as the active replica fails, or when an administrator explicitly transfers the leadership.

The figure below demonstrates an application, which consists of 3 nodes A, B, and C, where:
  - node A has 2 instances, with 2 replicas each
  - node B has 1 instance with 3 replicas
  - node C has a single instance with a single replica - the single replica is always active

[[https://github.com/felix-b/nwheels/blob/master/Docs/Images/nwheels-architecture-server-side-processes.png|alt=Processes in application tier]]

### Presentation tier

Presentation tier, also known as _client side_, consists of one or more _client apps_, or simply _apps_. 

> **Disambiguation**: the term _app_, or _client app_, is chosen in order to distinguish between user interface apps and the _application_, which is the enterprise application as a whole. 

Presentation tier can be implemented on various platforms and in different flavors, for example:
- a desktop app, implemented for Windows, Linux, and Mac
- a single-page web app with responsive design
- native mobile app, implemented for Android, iOS, and Windows Phone
- Smart TV application, implemented for LG, Samsung, and the Smart TV Alliance SDKs
- IVR (interactive voice recognition) 

> It worth nothing that in contrast to other types of apps, IVR apps are actually implemented by server-side components and run in a server process.

The apps are defined as user interface models, using _UIDL_, which stands for _User Interface Definition Language_. UIDL is explained later in the document. For now, we'll just mention that the responsibility of a client app is:
- Request user interface model (or simply UIDL) from the application tier
- Execute user interaction according to the model
- Request functionality from the application tier when so is prescribed by the model.


***

The apps are defined as user interface models, using _UIDL_, which stands for _User Interface Definition Language_. UIDL is a conceptual model, which focuses on:
- composite structure of the app and its UI parts
- data binding and interaction between the UI parts
- binding of UI parts to data and functions provided by the application tier

Presentation tier can be implemented on various platforms and in different flavors, for example:
- a desktop app, implemented for Windows, Linux, and Mac
- a single-page web app with responsive design
- native mobile app, implemented for Android, iOS, and Windows Phone
- Smart TV application, implemented for LG, Samsung, and the Smart TV Alliance SDKs
- IVR (interactive voice recognition) 

Each implementation provides consistent look and feel which are native to its platform, e.g. mobile phone or a desktop app. Since all implementations adhere to the model, application developers usually don't need to possess expertise in each of the 

> It worth nothing that in contrast to other types of apps, IVR apps are actually implemented by server-side components and run in a server process.

UIDL is not concerned with low-level presentation details such as background color or layout of controls.

Thus, the responsibility of a client app is:

1. Request user interface model (or simply UIDL) from the sever
1. Execute user interaction according to the model




 in UIDL. It can be implemented in a variety of user interaction platforms. For example, it can be a web browser, a native mobile app, or a desktop GUI app. It can also be a server-side component, like with an IVR app. 

The client side is responsible for requesting UIDL definitions of client apps from the server, and running user interface according to those definitions.

