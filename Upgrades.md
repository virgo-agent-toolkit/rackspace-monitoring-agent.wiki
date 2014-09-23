Note: All upgrades are initiated by the endpoint.

## Linux

The monitoring agent, on upgrade request, will first send a HTTP request to the https://[endpoint IP]:443/VERSION. If this request succeeds and the version returned is greater (semver) than the currently running version, then the agent attempts to download the binary and signature payload. These files are downloaded to the `/var/run/rackspace-monitoring-agent/downloads/unverified/` directory. The signature is checked with x509 validation. If the signature validates, then the binary is moved into `/var/lib/rackspace-monitoring-agent/exe/rackspace-monitoring-agent` (the 'B' location). Depending on the flags passed to the agent, the agent may shutdown gracefully (upstart or systemd based systems), or restart via the `/etc/init.d` script.

On unix systems, the binary located in `/usr/bin/rackspace-monitoring-agent` (the 'A' location) is executes the binary in the 'B' location to see if it is newer. If the binary in the 'B' location is newer, then the agent is exec'ed off to the new one. If a user upgrades their agent via the package manager (yum or apt-get), then this version check will be the same, and the 'A' binary (the default one) will continue to run. This allows for agents to be kept up to date via the local system, and allow for hotfixes pushed by us.

## Windows

The monitoring agent, on upgrade request, will first send a HTTP request to the https://[endpoint IP]:443/VERSION. If this request succeeds and the version returned is greater (semver) than the currently running version, then the agent attempts to download the new MSI installer. This file is downloaded to the user's application data directory; so when run as an installed service this is `C:\Windows\system32\config\systemprofile\AppData\Local\Rackspace Monitoring\runtime\downloads\unverified\`. The internal MSI signature is checked to ensure the hash is valid and the signed MSI is trusted. If the signature validates and the version of the MSI is greater than the exisitng process version, the new MSI is installed.  Installing the new MSI will automatically stop the service, install the new files, and start the service.

## Server Side (MaaS)

All upgrades are initiated server side with `/opt/ele/dev-bin/ele-agent-upgrade`. This tool allows for upgrades to be initiated in the following ways:

* Datacenter
* Account
* Agent ID

Example:

`
/opt/ele/dev-bin/ele-agent-upgrade --account-id=acOne
`

_Note: --kamikaze must be used to perform the action._