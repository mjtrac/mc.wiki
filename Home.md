# Welcome to the mc wiki!

## Plans
Modify route policy to enable automatic save of properties and/or headers at start/end based on characteristics of route.
Modify actual save routine to enable save of properties and/or headers in addition to bodies.
Sample routes mimicking HIE use cases for HL7v2: 
* receive once, send to one or many based on message header.
* general filtering based on message header or contents
Sample routes for comms with FHIR servers.
Sample "type specific" screen for creating FHIR queries or MLLP routes off choice boxes?
Route generation from the other Connect's channel xml?
User guide.

## Issues
Hibernate seems to log to stdout or stderr, not log, at least in mc.
Need to test remote server certificate validation (no real certs to validate against)
Eliminate obsolete imports, rearrange repository/controller/entity based on best practices
Pursue expanding docker/podman memory to run containerized, with parallel pgsql container.
