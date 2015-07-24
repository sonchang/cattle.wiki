# Internal load balancing
**Example:**

Setup is 2 hosts: `A`, `B`

Stack is: `test1`

**compose.yml:** (combined docker + rancher ymls)
    lb:
      image: sonchang/netscaler (obviously will not be sonchang/netscaler)
      labels:
        io.rancher.vip_consumer: true
      links:
      - web:web
      - db:db
    web:
      image: nginx
      scale: 1
      links:
      - db
    db:
      image: mariadb
      scale: 2

Containers are deployed as follows:

- A:
  - web
  - db1
  - netscaler global container (including cattle controller)
- B:
  - db2
  - netscaler global container (including cattle controller)

Since cattle will see that a "VIP consumer" is specified for the stack???, it will create a DNS entry that points the **web** and **db** services to the WEB_VIP and DB_VIP.

Netscaler controller container will periodically poll metadata service (FUTURE enhancement: possibly subscribe to events):

http://metadata:8083/latest/stacks

Response:

    {
      "name": "test1",
      "services": [
        {
          "name": "db",
          "containers": [
            {
              "name": "test1_db_1",
              "ip": "10.42.110.1"
            },
            {
              "name": "test1_db_2",
              "ip": "10.42.128.3"
            }
          ],
          "stack_name": "test1",
          "ip": %{DB_VIP}
        },
        {
          "name": "web",
          "containers": [
            {
              "name": "test1_web_1",
              "ip": "10.42.152.5"
            }
          ],
          "stack_name": "test1",
          "ip": %{WEB_VIP},
          "links": ["db"]
        }
      ]
    }

The same stack metadata answer will be on both hosts since containers from the stack are deployed to both hosts.
For each of the services, the controller will program the Netscaler to load balance the service's IP to the individual IPs of the containers for that service.  In the above example, the following REST API calls will be made:

* For **db** service:
  * Create service "test1_db_1":

 POST to `/nitro/v1/config/service`
 with:

      {
        "service": {
          "name": "test1_db_1",
          "servicetype": "ANY",
          "ip": "10.42.110.1",
          "port" : "*"
        }
      }

  * Create service "test1_db_2":

 POST to `/nitro/v1/config/service`
 with:

      {
        "service": {
          "name": "test1_db_2",
          "servicetype": "ANY",
          "ip": "10.42.128.3",
          "port" : "*"
        }
      }

  * Create lbvserver "test1_db":

 POST to `/nitro/v1/config/lbvserver`
 with:

      {
        "lbvserver": {
          "name": "test1_db",
          "servicetype": "ANY",
          "ipv46": "%{DB_VIP}",
          "port" : "*"
        }
      }

  * Bind lbvserver to services:

  POST to `/nitro/v1/config/lbvserver_service_binding/test1_db`
  with:

      {
        "lbvserver_service_binding": {
          "name": "test1_db",
          "servicename": "test1_db_1",
        }
      }

      {
        "lbvserver_service_binding": {
          "name": "test1_db",
          "servicename": "test1_db_2",
        }
      }

* For **web** service, similar to above

## Rancher controller for Netscaler

* A hash value of the response from the metadata server can be used (unless there's timestamp info), or some other sequential # can be used to detect when changes occur within cattle (scale up/down, new services, etc...)
* Also, the controller will need to be able to easily diff the changes and make the appropriate Netscaler API calls.

# NOTE
When Netscaler (nme image) is deployed into cattle's managed network, we'll need to also create a SNIP within Netscaler using the rancher IP for the container.

POST to `/nitro/v1/config/nsip`
with

      {
        "nsip": {
          "ipaddress": "10.42.0.123", // should be rancher IP for nme container
          "netmask": "255.255.0.0",
          "type": "SNIP"
        }
      }
# External load balancing
lb:
  image: sonchang/netscaler
  ports:
  - 80
  - 82:81
  links:
  - web:web

