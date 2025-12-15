## Description
This repo contains the config files and commands used to create an example of OSSMv2 Federation with 2 meshes in the same cluster.

It is assumed that:
- The Service Mesh Operator is installed.
- The namespaces of the 2 meshes are already created with the belows commands.
  
  `oc create ns red-mesh-system`
  
  `oc create ns blue-mesh-system`
<br />
<br />

### Config check of `ServiceMeshPeer`
`oc -n red-mesh-system  get ServiceMeshPeer blue-mesh -o yaml | yq 'del(.status)'`

`oc -n blue-mesh-system get ServiceMeshPeer red-mesh  -o yaml | yq 'del(.status)'`

<br />

### Status check of `ServiceMeshPeer`
`oc -n red-mesh-system  get ServiceMeshPeer blue-mesh -o yaml | yq .status`

`oc -n blue-mesh-system get ServiceMeshPeer red-mesh  -o yaml | yq .status`
