##New models
* 'label' with fields 'name', 'type'
  * 'name': name of the label
  * 'type': TBD whether we should keep this or not
* 'instancelabelmap'
* 'hostlabelmap'

Basically, allows you associate label(s) to instances or hosts.

## Public API
'container': New actions 'addlabel', 'removelabel'

'host': New actions 'addlabel', 'removelabel'

'label': Simplified process lifecycle: create/remove

## Why?
To be able to use the labels to help specify rules/filters for the scheduling of container deployments

## Environment variable definition
-e constraint:{label_key==label_value}
where label_key can be a custom value or one of the following standard ones sourced from **docker info** : storagedriver, executiondriver, kernelversion, operatingsystem

-e affinity:container=={other_container_name or id}

-e affinity:image={image_name or id}

*Phase 1: Support for soft affinities via the ~ expression*

**Question:** Does "port filter" need to be specified? or is it always enforced?

**Question:** Are dependency filters declared using a new cmdline parameter?
* Shared volumes: --volumes-from=dependency
* Links: --link=dependency:alias
* Shared network stack: --net=container:dependency

**Additional research:** Docker GET /exec/(id)/json returns info that is gathered by the **docker info** command.  However, how do we obtain this info without first deploying a container?

*Potentially phase 2: Support for* **go** *regular expressions*

#Appendix#

Sample host information:

    {
      "fields": {
        "reportedUuid": "fb605b0b-f213-412f-bed6-234a89a0e2fe",
        "type": "host",
        "physicalHostUuid": "7cb89135-6030-48ec-a009-aad41844ee3e",
        "info": {
          "osInfo": {
            "versionDescription": "trusty",
            "kernelVersion": "3.18.5-tinycore64",
            "distribution": "Ubuntu",
            "version": "14.04",
            "dockerVersion": "Docker version 1.5.0, build a8a31ef"
          },
          "cpuInfo": {
            "count": 8,
            "cpuCoresPercentages": [
              0.21,
              0.565,
              0.904,
              0.347,
              0.826,
              1.27,
              0.065,
              0.289
            ],
            "loadAvg": [
              0.02,
              0.08,
              0.07
            ],
            "mhz": 2210.338,
            "modelName": "Intel(R) Core(TM) i7-4770HQ CPU @ 2.20GHz"
          },
          "memoryInfo": {
            "memTotal": 2007.906,
            "swapTotal": 1434.145,
            "cached": 185.699,
            "swapCached": 0.0,
            "swapFree": 1434.145,
            "memAvailable": 1635.586,
            "memFree": 1678.313,
            "inactive": 119.238,
            "active": 156.703,
            "buffers": 34.305
          },
          "diskInfo": {
            "mountPoints": {
              "/dev/sda1": {
                "total": 18603.41,
                "free": 12721.297,
                "used": 5882.113,
                "percentUsed": 31.62
              }
            }
          }
        }
      }
    }