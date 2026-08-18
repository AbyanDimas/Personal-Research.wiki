# Opentack Research Wiki

This wiki collects lab notes, tutorials, and research write ups from hands on infrastructure experiments. Each topic is split into several pages so it stays easy to navigate and easy to extend later.

## Current topics

### OpenStack DevStack Lab

A two node DevStack deployment on deliberately low spec VMs, 4GB RAM and 60GB storage per node, documenting what breaks, why, and how to work around it.

1. [[Overview and Architecture|OpenStack-DevStack-Overview]], why this setup, node layout, and the architecture diagram
2. [[Prerequisites and Environment Setup|OpenStack-DevStack-Prerequisites]], swap, non root stack user, cloning DevStack
3. [[Installation and Configuration|OpenStack-DevStack-Installation]], full local.conf for both nodes, run order
4. [[Verification and Limitations|OpenStack-DevStack-Verification-and-Limitations]], post install checks, SSH behavior, known constraints
5. [[References|OpenStack-DevStack-References]], official docs and sources cited throughout

## Adding new topics

Use the [[Page Template|Page-Template]] as a starting point for new tutorials or research write ups, and check the [[Roadmap]] for planned topics. Keep each new topic split into its own set of pages, overview, setup, execution, results and limitations, references, the same way the DevStack lab is structured, so the sidebar stays organized as more content gets added.