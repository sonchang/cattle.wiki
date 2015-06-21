# Vision
Imagine having a global repository of applications or micro-services that can be easily deployed into any environment with essentially just a click of a button.

Example:

1. Lets say you have 3 hosts.
2. You've decided you want to use **zookeeper** in your application and would like it to run it in a clustered manner (a quorum of 3).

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

# `rancher-compose`
With `rancher-compose`, we're almost there.

**Compose** allows us to specify how an entire application or individual services are defined.  However, services often require some degree of configuration: passwords, log directories, port numbers, host names, etc... 

There are many ways this can be achieved:

* A custom docker image can be built with the configuration already baked in the image
* The service itself or some bootstrapping script can pull down these configuration values from some server.  However, the location of this server as well as connection credentials will still need to be supplied somehow.
* Configuration data can be specified in the environment variables in the compose file.
* A mixture of the above mechanism can be used.  For example, the location for a configuration server + the connection credentials can be specified in environment variables.

# Generalizing `rancher-compose`

What if we were able to generalize the `compose.yml` file?

Example:

    some_service_def:
      labels:
        io.rancher.scheduler.global: 'true'
        io.rancher.scheduler.affinity:host_label_ne: ${offlimits_host_label}
      ports:
        - "${port}"
      environment:
        - DEBUG
      tty: true
      image: ubuntu:14.04.2
      stdin_open: true
      scale: ${scale}
      volumes:
        - ${log_dir}
      fields_metadata:
        scale: 
          type : int
          default: 3
        port:
          type: int
          default: 8080
        log_dir:
          type: string
          default: "/var/log"
        offlimits_host_label:
          type: string

`fields_metadata` allows package builders to specify a list of user supplied fields with type and default values.  These field values can be substituted in the other parts of the compose file.

# Special cattle supplied runtime environment variables

* ${cardinal_number}: for scaled services, this is the cardinal number in the scale
* ${host}: domain name for individual host within the service
* ${domain_name}: domain name for service
* ${all_domain_names}: comma-separated list of all host domain names within the service
* ...TODO

# Packaged, distributed, abstracted for application builders

This `compose.yml` file can now be packaged, distributed, and essentially hidden or abstracted for application builders.
