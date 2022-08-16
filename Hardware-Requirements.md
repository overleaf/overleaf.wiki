When provisioning hardware to run Overleaf, the main factor to consider is how many concurrent users will be running compiles.

For example, if you have a license for 100 total users, but only expect ~5 to be working at the same time, the minimal install will be sufficient. If you expect a higher proportion to be working (and compiling) simultaneously, you should consider provisioning a higher-specced server.

## Minimal install

A minimum base requirement of 2 cores and 3GB memory is required for basic operations with around 5 concurrent users. This minimum requirement will also be sufficient for larger groups where there is less concurrent usage, or where it is ok for compile times to be longer during heavier usage.

## Scaling

As a rule of thumb, to provide a high and consistent level of service, 1 cpu core and 1gb of memory should be added to the minimal install for every 5-10 concurrent users. 

This should only be taken as a guide, as factors such as the size of typical documents (larger documents use up more compile resources), how often users compile, and what tolerance there is for longer compile times during heavy usage, all affect the level of provisioning required.

If you are considering using a NFS filesystem please have a look at [this section in the Troubleshooting page](https://github.com/overleaf/overleaf/wiki/Troubleshooting#running-overleaf-with-a-nfs-filesystem).

**Example:** if you are running an Overleaf Server Pro installation for 300 total users, and regularly expect 30-60 of those users to be compiling documents at the same time, 8GB and 7 Cores (5 cores + 5GB + base of 2 cores & 3GB) should provide sufficient resources for your users to have a consistently high level of service.
 
## Large deployments

Many of our customers look to deploy Overleaf Server Pro organization wide, or across large teams. In those situations, it is difficult for us to advise on specific setup requirements, because the use cases and underlying hardware available can be quite varied. 

**Example:** To give an example of the hardware requirements for a larger deployment, a Server Pro installation for 1,000 total users has been set up successfully using a single server provisioned with two 4-core processors and 32GB of system memory. This has been sufficient for the team’s needs over the past year of usage. 

_Request for examples:_ If you have installed Overleaf at your organization and would like to share details of your set up to help us add to this section, please [let us know](https://www.overleaf.com/contact).

## CPU speed

LaTeX is a single threaded program, meaning it can only utilize one cpu core at a time. The CPU is also the main limitation when compiling a document. Therefore the faster the single core performance of your CPU the faster you will be able to compile a document. More cores will only help if you are trying to compile more documents than you have free cpu cores.