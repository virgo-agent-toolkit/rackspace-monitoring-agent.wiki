## Linux

The monitoring agent, on upgrade request, will first send a HTTP request to the https://[endpoint IP]:443/VERSION. If this request succeeds and the version returned is greater (semver) than the currently running version, then the agent attempts to download the binary and signature payload. These files are downloaded to the `/var/run/rackspace-monitoring-agent/downloads/unverified/` directory.

The signature is checked with x509 validation. If the signature validated, then the binary is moved into `/var/lib/rackspace-monitoring-agent/exe/rackspace-monitoring-agent`.

## Windows