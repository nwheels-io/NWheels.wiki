## An opportunity

According to our observations, commonality in the needs of enterprise application projects is significantly higher than variability. 

NWheels takes this as an opportunity to cut project costs and timeframes. It supplies ready architectures, implementations, and answers to common requirements, issues, and concerns. Those are field-proven solutions based on best known practices by time of writing, and as such, they lower overall technical risk of the project. 

## Focus on coding

NWheels lets you focus on coding. You code conceptual models of domains and user interfaces, the domain logic, and all kinds of tests. Programming model exposed by NWheels naturally steers you into writing concise and expressive code. Then, in no time, and at any time, all of the surrounding machinery is up and running, with derivative and repetitive parts (which you didn't have to code) generated and late-compiled on the fly against a concrete technology stack that you picked. 

## Save time

Having all of the mechanical coding tasks handled for you by the platform, you are left with the most important piece - the unique features of your application. The time freed up from coding all those HTML markups, API controllers, data contracts, SQL queries, interactions with MQ connectors, etc etc, can now be put into deeper investigation of domain concepts, and the different ways of expressing them in code.

## Experimentation

The short code-and-see-it-running cycles allow for immediate and repetitive field-testing of your decisions as you go. For example, you can change a few lines of code in a domain model (imagine replacing a one-to-many relationship with its many-to-many counterpart), and quickly see the impact it had on user interfaces and persisted data, and even stress/load-test it in an elastic horizontally scalable deployment. This gives another significant decrease in technical risk, because great deal of experimentation can now be done easily, up-front and whenever a doubt arises.

## Vendor lock-in

The core part of NWheels is its execution platform for server-side components. Among other capabilities, the platform includes features typically offered as part of cloud vendors PaaS, such as runtime metrics collection, API backends, and message buses, to name just a few. That is to say, in hybrid and cloud deployments NWheels takes on a role of PaaS, and lets you use IaaS-level hosting plans instead. Such tactics steer you clear of vendor lock-in, cut the PaaS component off your hosting costs, and make cross-vendor failover possible. 

## Domain model

Server-side components are responsible for execution of domain models and logic. Domain models are based on the concept of Domain-Driven Design (DDD). On one hand, DDD is commonly recognized as beneficial for application development. On the other hand, technology abstraction and proper layering, which are required by DDD, are expensive and complex to implement. NWheels however, supplies those both ingredients built in, and the major part of complexity and cost goes away. In fact, with NWheels both CRUD-like anemic models, and both rich domain models are programmed using same techniques - except that in the latter, domain objects have methods that encapsulate logic and behaviors. 

## Processing drivers

Domain models are passive in their nature, they contain behaviors that have to be triggered in some way. NWheels complements that with many ways of triggering domain functions, such as backend APIs, work item queues, scheduled jobs, workflows, publish/subscribe, and rule engines. 

## User interface

User interfaces are implemented as presentation engines, which execute conceptual UI models. The UI model is rather high level, it describes overall structure and navigation, interaction between UI parts, and bindings to domain objects, such as entities and transaction scripts. Domain bindings generate calls to backend server APIs, which are provided transparently by the platform, and need not be explicitly coded. Visual details and layouts are abstracted out of the UI model, because one-size-fits-all approach here would be wrong. Instead, pluggable sets of themes, distinct for each presentation platform, make the GUI look and feel stunning and native to the platform at hand. Variety of platforms are covered, such as web, native mobile apps, desktop apps, and even less common ones like Smart TV and IVR. 

## Logging and metric collection

Runtime events and metrics are easy to report and analyze. Every log message is treated as an event with a formal signature, potentially important for analysis (e.g. system health assessment or production intelligence). 

## Customizations

Another important aspect, especially for off-the-shelf products, is customization - for example, adaptation to different verticals, countries/regions, distribution partners, and specific customers. Equally important is the ability to turn features and subsystems on and off for flexible pricing. If not done correctly, those can become a huge problem. With NWheels, all those are packaged into sets of pluggable modules and features. All customizations are kept in the same codebase and versioned together with the main product, which greatly reduces maintenance overhead. Deployment for a customer (or a server process dedicated to a customer in multi-tenant deployments) includes set of modules and features appropriate for that specific customer. 

Customizations can extend or otherwise alter the logic and the models of domains and user interfaces. Moreover, if designed to treat distinct aspects, customizations can be authored as stackable layers for code reuse and consistency - e.g. an adaptation to a vertical can be combined with an adaptation to a region, and those only need to be developed and maintained once. For distributed partners that have their own professional service teams, a partner can manage its own development cycle and a separate codebase, getting white-label distribution from software vendor, then developing its own customizations on top of it.

## Fine-tuning

The downside of relying on an infrastructural framework is always the loss of control. Now you cannot just tweak a specific place on a web page, or a specific field in a database, because "this is how the infrastructure works". In order to minimize this problem, NWheels provides fine-tuning APIs in many areas, which allow you override default behaviors. With its "all-pluggable" architecture, NWheels allows custom implementations of almost any infrastructure component. It even steps back completely where you want to be in full control. For example, in a web user interface, beyond the extensible set of client-side themes, you can bring your own HTML, CSS, and JavaScript assets for a specific place in a web app, or even replace the client side of the web app entirely.
