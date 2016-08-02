An enterprise application built with NWheels follows typical 3-tier architecture, where the tiers are defined as follows:

 - **Presentation** tier - a thin layer responsible for user interaction; delegates all other functions to business tier.
 - **Business** tier - responsible for execution of processing logic and business rules.
 - **Data** tier - responsible for persistence of application data.

In short though, an enterprise application is divided into a server side (Business and Data tiers) and a client side (Presentation tier). 

### Server Side

Server side is the heart of the application. It consists of one or more processes running on one or more server machines. The processes are organized in a hierarchy as follows:

 - Application: represents enterprise application as a whole; this is the root of the hierarchy.
 - Node: is a type of server process; an application consists one or more nodes. For example, an e-commerce application can consist of FrontEnd node that serves requests from web apps, a Transaction node, which manages orders lifecycle, and a Reporting node, which is responsible for producing reports.
 - Instance: is a specialization of Node, so that every Node has one or more Instances.
 - Replica: 


### Client Side

Client side consists of one or more apps defined in UIDL. It can be implemented in a variety of user interaction platforms. For example, it can be a web browser, a native mobile app, or a desktop GUI app. It can also be a server-side component, like with an IVR app. 

The client side is responsible for requesting UIDL definitions of client apps from the server, and running user interface according to those definitions.

