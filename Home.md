#contrail-heat

## Release R2.x

In Release 2.x, we supported a few contrail heat resources which were hand coded.
These contrail-heat resources are Version 1 resources (**OS::Contrail::\<ResourceName\>**).
Here is the link of all the hand-written plugin resources supported by contrail-heat in Release 2.x
https://github.com/Juniper/contrail-heat/tree/master/contrail_heat/resources

* OS::Contrail::AttachPolicy  
* OS::Contrail::NetworkIpam  
* OS::Contrail::NetworkPolicy  
* OS::Contrail::PhysicalInterface  
* OS::Contrail::PhysicalRouter  
* OS::Contrail::PortTuple  
* OS::Contrail::RouteTable  
* OS::Contrail::ServiceHealthCheck  
* OS::Contrail::ServiceInstance  
* OS::Contrail::ServiceTemplate  
* OS::Contrail::VirtualMachineInterface  
* OS::Contrail::VirtualNetwork  
* OS::Contrail::VnSubnet  

## Release R3.x

With Release 3.0, contrail-heat resources and templates are being auto-generated from the Schema.
These contrail-heat resources are Version 2 resources (**OS::ContrailV2::\<ResourceName\>**).

The generated resources/templates are part of the python-contrail package and located in _**/usr/lib/python2.7/dist-packages/vnc_api/gen/heat/**_ directory in the target installation. This directory has three sub-directories

* **resources**: This sub-directory contains all the resources for the contrail-heat plugin. It runs in the context of the heat-engine service.
* **templates**: This sub-directory contains template for each resource. They are sample templates with every possible parameter in the schema. They should be used as a reference when you build up more complex templates for your network design.
* **env**: This sub-directories contains environment for input to each template.

Here is the link of all the generated plugin resources supported by contrail-heat in Release 3.x

https://github.com/Juniper/contrail-heat/tree/master/generated/resources

### Deprecation of heat resources

Heat resources Version 1 with hierarchy OS::Contrail::\<ResourceName\> will be deprecated. Hence service chains should not be created using V1 heat templates. These heat resources will be available only to help with transition to the new version. Existing V1 templates will continue working for now.

Starting 3.0.2 a new version (V2) has been introduced OS:ContrailV2:\<ResourceName\>. In this version all Contrail resources have been auto-generated for heat CRUD operations. In addition a new version for service chaining (V2) has been introduced with port-tuple. Service chaining should now use port-tuple based mechanism in V2.

### Release 3.0.0 and heat
Contrail 3.x + Heat requires 3.0.2 as a minimum. Customers running previous 3.0.0 and willing to use Contrail Heat resources should upgrade. In other words, all R3.0 releases prior to 3.0.2 would not support heat.

### Version-2 heat templates
The Version-1 heat templates used in R2.x releases, would still work in the R3.x release but they are being deprecated. 
We advise customers to rewrite the heat templates with the version-2 format. Example templates are here.  
https://github.com/Juniper/contrail-heat/tree/master/contrail_heat/new_templates

