# Overview
## Current state
Users can define and launch a service potentially consisting of multiple sub-services into an environment.  This service is defined with a `docker+rancher.yml` file that may contain information (such as password, port #, log directories, etc...) specific to this environment.

Example:

    service_a:
      labels:
        io.rancher.scheduler.global: 'true'
      ports:
        - 8080
      environment:
        - DB_USER=service_user
        - DB_PASSWORD=some_password
      image: sonchang/service_a
      volumes:
        - /var/log

If this `docker+rancher.yml` file was copied and supplied to someone else to use, they would have to manually identify what needs to be changed in the file before running `compose up` on it.  For example, they would almost certainly have to change the **DB_USER** and **DB_PASSWORD** environment values and possibly the expose **port** if they have a port conflict.

It would be nice if it was possible to package this service up generically.  Likewise, it would be nice if you could put this package into some repository.  And even better would be if you could limit who has access to this repository.

## Proposal

There are 2 elements to the proposal which are mostly orthogonal to each other:

1. **Rancher Package**: How to generically package services?
2. **Rancher Catalog**: How to manage or distribute these "packages"?

I listed "Rancher Package" first since I think it's necessary to understand and solidify this concept first before delving into "Rancher Catalog".

# Rancher Package

## `rancher-compose`

With `rancher-compose`, we're almost there.

**Compose** allows us to specify how an entire application or individual services are defined.  However, services often require some degree of configuration: passwords, log directories, port numbers, host names, etc... 

There are many ways this can be achieved:

* A custom docker image can be built with the configuration already baked in the image
* The service itself or some bootstrapping script can pull down these configuration values from some server.  However, the location of this server as well as connection credentials will still need to be supplied somehow.
* Configuration data can be specified in the environment variables in the compose file.
* A mixture of the above mechanism can be used.  For example, the location for a configuration server + the connection credentials can be specified in environment variables.

## Generalizing `rancher-compose`

What if we were able to generalize the `compose.yml` file?  By replacing all the environment configuration information with a macro, we now have a `generic-compose.yml` file template.  In the below example, we have the same .yml file except some values have been substituted with a macro of the form **${name}**.

Example:

    service_a:
      labels:
        io.rancher.scheduler.global: 'true'
      ports:
        - ${port}
      environment:
        - DB_USER=${db_user}
        - DB_PASSWORD=${db_password}
      image: sonchang/service_a
      volumes:
        - ${log_dir}

With a generic `.yml` template file like above, we can feed it through a pre-processor to do the variable substitutions to produce a **concrete** compose file that can be used by docker `compose`.

To do this variable substitution, it might be nice to know a little bit more about these variables.  One possibility is to define this in a new field **user_fields_metadata** within a .yml file (or could just be part of the service .yml file).

    user_fields_metadata:
      port:
        type: int
        description: "This is the API port"
        default: 8080
      db_user:
        type: string

Some applications may require information that is only known by cattle when the service is actually started up.  For example, host name.  So it may be useful to have a set of **system_fields_metadata**.  These **system_fields_metadata** are special cattle supplied runtime environment variables.

* ${cardinal_number}: for scaled services, this is the cardinal number in the scale
* ${host}: domain name for individual host within the service
* ${domain_name}: domain name for service
* ${all_domain_names}: comma-separated list of all host domain names within the service
* ...TODO

# Rancher Catalog

Imagine having a global repository of applications or micro-services that can be easily deployed into any environment with essentially just a click of a button.

Example:

* Lets say you have 3 hosts.
* You've decided you want to use **zookeeper** in your application and would like it to run it in a clustered manner (a quorum of 3).

From the cattle UI:

3. You find **zookeeper** in a repository of applications, select it, and click **Install**.
4. You fill out a form with some minimal configuration information (some of which have default values available).
5. You click **Start services**.
6. You now have a zookeeper cluster that you can use in conjunction with other components in your application.

Or from the command line:

3. You download a .zip file representing a zookeeper package.
4. You run `rancher-compose` supplying it the .zip file.
5. You fill out a form with some minimal configuration information (some of which have default values available).
6. You now have a zookeeper cluster that you can use in conjunction with other components in your application.



# Packaged, distributed, abstracted for application builders

This `compose.yml` file can now be packaged, distributed, and essentially hidden or abstracted for application builders.
