## System Architecture
The system architecture of HUMAN is divided into two layers; the Routing layer and the Execution layer. The Routing Layer is an entry point into the protocol and is responsible for ensuring that jobs are routed to the chain that provides the best execution terms (e.g lowest tx cost, number of tx's per block etc).  It is also responsible for enforcing the staking and slashing rules, which incentivize network actors to behave honestly.  All network participants must stake to the staking contract before they are allowed to launch jobs into the network.  The Execution layer is responsible for executing jobs and verifying that they were completed correctly. 

## Routing Layer
As mentioned above, the Routing Layer acts as the entry point into HUMAN.  All jobs must pass through this layer before they can be distributed to individual worker.  This layer relies on The Graph to provide real-time metrics for each chain within the execution layer.  In this was it is able to determine which chain offers the fastest, cheapest and most reliable job completion capacity at that instant.

## Execution Layer
The Execution Layer is responsible actually executing the job, i.e for distributing the job to workers, validating their responses, settling worker payments and maintaining their reputations.  Our core smart contracts are deployed to multiple chains, when a job is routed to a particular chain, it is executed using the contracts for that chain.  

## Components and Layers
There are a number of components that work together to orchestrate the creation and completion of jobs.  The components are:

### Job Launchers
Network actors, who provide a job launching service to whoever requires it.  They act as a gateway into HUMAN and allow you to create jobs which will be launched into the HUMAN network.

### Exchange Oracles
Network actors, who are responsible for distributing tasks out to workers.  They listen to the on-chain events and when they detect a job that is in a pending state, they claim it and distribute the tasks contained within to HUMAN workers.

### Recording Oracles
Network actors, who validate the responses of workers

### Reputation Oracles
Network actors, who are responsible for maintaining worker reputations and pay our workers based on their reputations