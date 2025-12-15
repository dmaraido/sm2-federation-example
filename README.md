## Description
This repo contains the config files and commands used to create an example of OSSMv2 Federation with 2 meshes in the same cluser.

It is assumed that:
- The Service Mesh Operator is installed.
- The namespaces of the 2 meshes are already created with the belows commands.
  
  <code> oc create ns red-mesh-system </code>
  
  <code> oc create ns blue-mesh-system </code>
