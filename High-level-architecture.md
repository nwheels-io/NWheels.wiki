An enterprise application built with NWheels follows typical 3-tier architecture, where the tiers are defined as follows:

 - **Presentation** tier
   - is a thin layer responsible for user interaction.
   - delegates all other functions to application tier through REST API.
 - **Application** tier
   - is responsible for execution of processing logic and business rules
   - exposes communication endpoints for UI applications and B2B integrations.
 - **Data** tier 
   - is responsible for persistence of application data.

To put it even simpler, an enterprise application is divided into a server side (application and data tiers) and a client side (presentation tier). 

It worth nothing that some client applications (for example IVR), are implemented completely by server components, and are deployed on server side.

### Server Side

Server side is the core part of the application. The application tier consists of one or more processes, running on one or more server machines. 

The processes are classified by node, instance, and replica, as explained below:

 - **Node** is a type of server process. It is characterized by set of loaded modules and features, as well as node-specific configuration settings. An application always consists of one or more nodes.
 - **Instance** is a specialization of node. While sharing same set of modules and features, different instance of the same node may target different partitions of data, or be integrated with different external systems and services. Instances can also override necessary configuration settings, which they inherit from their node. A node always has one or more instances.
 - **Replica: 


### Client Side

Client side consists of one or more apps defined in UIDL. It can be implemented in a variety of user interaction platforms. For example, it can be a web browser, a native mobile app, or a desktop GUI app. It can also be a server-side component, like with an IVR app. 

The client side is responsible for requesting UIDL definitions of client apps from the server, and running user interface according to those definitions.

