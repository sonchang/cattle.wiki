# Internal load balancing
**Example:**

Setup is 2 hosts: A, B

Stack is: test1

**compose.yml:**

    web:
      image: nginx
      links:
      - db
    db:
      image: mariadb
      scale: 2

Containers are deployed as follows:

- A: web, db1, netscaler global container (including cattle controller)
- B: db2, netscaler global container (including cattle controller)

Since cattle will see that a "VIP consumer" is specified for the stack???, it will create a DNS entry that points the **web** and **db** services to individual VIPs.

Netscaler controller container will periodically poll metadata service with:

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
  * Create service "test1_db_1": POST to /nitro/v1/config/service with: { "service": { "name": "test1_db_1", "servicetype": "ANY", "ip": "10.42.110.1", "port" : "*" } }
  * Create service "test1_db_2": POST to /nitro/v1/config/service with: { "service": { "name": "test1_db_2", "servicetype": "ANY", "ip": "10.42.128.3", "port" : "*" } }
  * Create lbvserver "test1_db": 
  * Bind lbvserver to services

# External load balancing
lb:
  image: sonchang/netscaler
  ports:
  - 80
  - 82:81
  links:
  - web:web

