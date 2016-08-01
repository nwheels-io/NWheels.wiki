## Metaphor

 - _**N**_ stands for .NET
 - _**Wheels**_ stands for wheels being re-invented over and over again by numerous software projects.

## Observations

 - Commonality in the needs of enterprise application projects is significantly higher than variability.
 - Solutions to lots of common requirements are captured by well-established patterns and architectural approaches.
 - The majority of implementation tasks are not unique, but rather repetitive, derivative, and mechanical.
 - Still, there is no single off-the-shelf framework that covers architecture and implementation of enterprise applications A to Z, while also minimizing efforts invested in non-unique tasks.
 - Existing infrastructural frameworks and libraries focus each on a specific layer or aspect, or cover only a subset of the architecture. Projects are left to combine their own technology stack out of multiple libraries and frameworks.
 - Certain architectures and services, such as in-memory data grid or runtime metric collection, are available as 3rd party products, or as part of  PaaS offered by cloud vendors.
 - Many projects attempt to capture recurring tasks and patterns into infrastructural frameworks of their own, each re-inventing the same wheels, as good as it is possible within the constraints of resources and time.
 - Application vendors and start-ups cannot afford home-grown infrastructural framework of high quality. They have to focus on delivering business value, or they risk running out of budget and time.
 - Projects that don't base development on a high-quality infrastructural framework, hit the wall later, as:
   - the system grows in size and complexity
   - stakeholders' expectations grow even more
   - lots of real users actually demand availability and reliability of operations

## Problems

 - There is a deadlock situation, in which:
   - on one hand, for teams to sustain high speed and low costs, applications must be based on high-quality infrastructural framework.
   - on the other hand, application vendors and start-ups cannot afford (and should not attempt) development of their own infrastructural frameworks.
   - thus, there should be an off-the-shelf A-to-Z infrastructural framework, which teams can use in their projects right from the start - but such framework does not exist.
 - Proprietary frameworks re-invented by projects on their own within very limiting constraints, don't do best in boosting team productivity and creating reliable operations, which compromises project success.
 - Enormous amounts of resources are invested in repetitive and mechanical tasks, resulting in high budgets, low stability, and long timeframes.
 - Reaction to changes in requirements is slow, because projects drag the ballast of derivative mechanical tasks, which need to be re-done as part of change.
 - Beyond initial prototyping, it is often impossible to play with alternative domain models in order to discover one that fits best: the cost of exchanging one model for another is prohibitive, for reasons already mentioned.
 - 3rd party products that support certain architectures and services, such as in-memory data grid and runtime metric collection, are often too expensive for lots of projects to purchase; such projects have to resort to less appropriate but cheaper solutions.

## Solution

If a high-quality infrastructural framework exists, which:

 - Supplies ready A-to-Z architecture that answers common questions and concerns
 - Supplies runtime platform that executes the architecture
 - Provides highly adaptive implementations of common requirements and ready models for common domains
 - Provides high-productivity framework for implementation of unique features
 - Minimizes or eliminates developers' efforts invested in non-unique tasks
 - Supports creation of free-style stunning user interface themes, native to interaction platforms
 - Deploys ready-to-use ALM/DevOps toolchain based on best known practices
 - Is easily adaptable to requirements of a specific project
 - Is built and maintained by open source community, which means that:
   - Quality is not exchanged for marketing targets
   - More talents are involved
   - Development is driven by community feedback

then:

 - Significant amounts of work will be saved; resources and timeframes required by projects will decrease dramatically
 - The technical risks of the projects will decrease
 - The deadlock situation of missing off-the-shelf framework will be resolved. Projects will be able to work both fast and right starting at day one.
 - Reaction to changes will be quicker and easier.
 - Prototyping and playing with alternative models will be almost instantaneous.
 - The global expertise of implementing enterprise applications will begin to gather in one place
