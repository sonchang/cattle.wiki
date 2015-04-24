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
