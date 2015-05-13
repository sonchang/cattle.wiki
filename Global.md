# Pending question
* Do we need to check for other allocation rules (affinity rules) for services that are marked as global?  I don't think **fleet** does this.  Only "host" label
* For services, are these mutually exclusive (setting scale versus setting global)?

# Current plan (assuming above answer is 'no')
* Create a post process handler for **hostLabelMap.create** to check all services and start up the service on this new host if the host label matches.  Since it's just a host label, we probably don't even need to check with the allocator.
* If an existing service is newly marked with 'global=true', iterate through all hosts and check the following: 1) host satisfies host label constraint 2) service isn't already running on host.  If those constraints are satisfied, start service on host
* If a new service is created with 'global=true'.  This is basically another variation of the previous scenario.

# Other considerations
* This may be more regarding general services, for dependent services (via volumes-from), if allocation cannot be found for primary services do we deactivate dependent services?  For example, "web" services depends on "logger" service via volumes-from.  Service is able to activate "logger" service but unable to allocate "web" service for some reason.  Do we keep "logger" activated or also deactivate it so the entire activation is considered one transaction?
