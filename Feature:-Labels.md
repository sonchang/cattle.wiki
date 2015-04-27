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

*Potentially phase 2: Support for **go** regular expressions*