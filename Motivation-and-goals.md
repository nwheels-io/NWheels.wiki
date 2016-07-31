## Metaphor

 - _**N**_ stands for .NET
 - _**Wheels**_ stands for wheels being re-invented over and over again by numerous software projects.

## Observations

 - Commonality in the needs of enterprise application projects is significantly higher than variability.
 - The majority of developers' tasks are not unique, but rather repetitive, derivative, and mechanical.
 - There is no single off-the-shelf infrastructural framework that covers typical enterprise application architectures A to Z; there are layer-wise and aspect-wise solutions.
   - This leaves the projects to sweat over connecting those diverse solutions together, filling in the gaps, and giving answers to uncovered issues and concerns.
 - Every project strives to re-invent mostly the same types of wheels for itself; lots of projects attempt to  create an infrastructural framework for application features, as good as it is possible within the constraints of resources and time.
 - Application vendors and start-ups cannot afford development of a high-quality infrastructural framework. They have to focus on delivering business value, or they risk running out of budget and time.
 - Projects that are not based on a high-quality infrastructural framework, hit the wall later, as:
   - the system grows in size and complexity
   - stakeholders' expectations grow even more
   - lots of real users actually demand availability and reliability of operations
 - Powerful infrastructural frameworks are provided as part of PaaS by cloud vendors; still, those frameworks only cover certain aspects, rather than architecture A to Z; they also impose vendor lock-in.
 - Certain architectures and services (for example, in-memory data grid, runtime data collection) are supported by expensive 3rd party products, which lots of projects cannot afford.

## Problems

 - The projects cannot work both fast and right starting at day one. This is a chicken-and-egg situation.
 - Proprietary re-invented wheels don't do best in boosting team productivity and creating reliable operations, which compromises project success.
 - Enormous amounts of resources are invested in repetitive and mechanical tasks, resulting in high budgets and long timeframes.
 - Reaction to changes in requirements is slow, because projects drag the ballast of derivative mechanical tasks, which need to be re-done as part of change.
 - It is often impossible to play with alternative domain models in order to discover one that fits best: the cost of exchanging one model for another is prohibitive, for reasons already mentioned.
 - In order to employ architectures like distributed cache, in-memory data grid, or runtime data collection, one has to either develop for a specific cloud (e.g. Microsoft Azure), or pay a high price for a 3rd party product. 

## Solution

If a high-quality infrastructural ecosystem exists, which:

 - Supplies ready A-to-Z architecture that answers common questions and concerns
 - Supplies runtime platform that executes the architecture
 - Provides highly adaptive implementations of common requirements and domains
 - Provides high-productivity framework for implementation of unique features
 - Minimizes or eliminates developers' efforts invested in non-unique tasks
 - Deploys ready-to-use ALM/DevOps toolchain based on best known practices
 - Is easily adaptable to requirements of a specific project
 - Is built and maintained by open source community, which means that:
   - Quality is not exchanged for marketing targets
   - More talents are involved
   - Development is driven by community feedback

then:

 - Significant amounts of work will be saved; resources and timeframes required by projects will decrease dramatically
 - The technical risks of the projects will decrease
 - The chicken-and-egg situation of avoiding investment in infrastructure layers, but then paying twice for doing so, will be resolved. Projects will be able to work both fast and right starting at day one.
 - It will be easier to quickly react to changes in requirements
 - The global expertise of implementing enterprise applications will begin to gather in one place
