# Implementation

Self-service deployment of remote-polling capability is implemented by the [Rackspace Monitoring Poller[(https://github.com/racker/rackspace-monitoring-poller). The specific motivation for that poller was for private network monitoring. As a result, the poller is configured is monitor within an allocated private zone.

# Historical Notes

Even though the agent checks are mostly used to poll metrics from the processes running on the same host, the design of agent allows it to be extended and poll metrics through the ports of other servers it can access. The remote polling is useful to provide server availability related checks.


## Benefit

* Lower cost
 * Lower operation cost: Allows teams that are already familiar with agent to deploy remote monitoring easily.
 * Lower feature development cost: The basic feature of agent can be re-used: securely communicating with the server, proxy support, detect disconnect, auto-upgrade, etc.
* Expanding the application of agent
 * Provide server availability monitoring (aka remote monitoring) for private networks (aka Private Network Monitoring) that can only be accessed from a server inside the network.
 * Provide capability to pull metrics of devices that don't have operating system to install agent on.
 * Provide the capability of 'agent-less' monitoring required for multi-tenant services that don't have host ownership.

## Requirements

We need to be able to deploy a version Virgo agent that allows us to execute the server availability checks (Ping, HTTP/HTTPS, SSH, TCP, etc.)

We should make the execution and metrics submission as close to the existing ones in the market as possible, to lower the cost of migration and the barrier of the adoption.

When deployed in the private monitoring zones owned by a single tenant, the agent needs to be able to execute the remote checks in a similar way but only able to submit the metrics for multiple entities.