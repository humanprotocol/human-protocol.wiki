The architecture of HUMAN is divided across two layers; the Routing layer and the Execution layer. The Routing Layer is an entry point into the protocol and is responsible for ensuring that jobs are routed to the chain that provides the best execution terms (e.g lowest tx cost, fastest finality time etc).  It is also responsible for enforcing the staking and slashing rules, which incentivize network actors to behave honestly.  All network participants must stake to the staking contract before they are allowed to launch jobs into the network.  The Execution layer is responsible for executing jobs and verifying that they were completed correctly. 

## Layers (Job Orchestration)
The protocol is distributed across two layers, each providing a specific purpose.

### Routing Layer
The Routing Layer is the entry point to the HUMAN Network.  All jobs must pass through this layer before they can be distributed to an individual worker.  This layer relies on The Graph to provide real-time metrics for each chain within the execution layer.  In this way it is able to determine which chain offers the fastest, cheapest and most reliable job completion capacity at the time of job creation.

### Execution Layer
The Execution Layer is responsible for the execution of a job, i.e for distributing the job to workers, validating their responses, settling worker payments and maintaining their reputations.  Our core smart contracts are deployed to multiple chains*, when a job is routed to a particular chain, it is executed using the contracts for that chain.  

## Components (Network Actors)
There are a number of components that work together to orchestrate the creation and completion of jobs.  The components are:

### Job Launchers (Community Operated)
The Job Launcher is a key component of the HUMAN routing protocol. It is a community operated application that acts as a gateway into the HUMAN network.  Through a job launcher, regular users are able to launch a variety of job types.  This makes the job creation process more user-friendly and accessible to those who need it.  

Job launcher operators are able to set their own fee's for providing this service.  They are also required to stake to a staking contract to ensure that they do not act maliciously.  It is also possible to launch a job directly into the network, but again the entity launching must stake before the job will be accepted into the network.

Job launchers can be tracked on the HUMAN Dashboard*

### Exchange Oracles (Community Operated)
Network actors, who are responsible for distributing tasks out to workers.  They listen to the on-chain events and when they detect a job that is in a pending state, they claim it and distribute the tasks contained within to HUMAN workers.  They are also responsible for receiving worker responses for tasks.  Once the exchange receives back the responses, it forward them to the recording oracle.

### Recording Oracles (Community Operated)
Network actors, who validate the responses of workers.  Recording Oracles are responsible for receiving worker responses, and validating that those responses meet a specified threshold.  The threshold is specified by the job requester at the time of job creation.

### Reputation Oracles
Network actors, who are responsible for maintaining worker reputations and pay out workers based on their reputations.