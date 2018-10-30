ArcGIS Enterprise is an ArcGIS deployment pattern that includes Portal for ArcGIS, ArcGIS for Server, and ArcGIS Data Store.

[Deploy a full stack ArcGIS Enterprise on a single machine](https://github.com/Esri/arcgis-cookbook/wiki/Deploy-a-full-stack-ArcGIS-Enterprise-on-a-single-machine) page describes how to deploy full stack Web GIS on a single machine.

The additional steps for manual deployment of highly available base ArcGIS Enterprise are described in these help topics:
* [Configuring a highly available portal](http://server.arcgis.com/en/portal/latest/administer/linux/configuring-a-highly-available-portal.htm)
* [Installing ArcGIS for Server on multiple machines](http://server.arcgis.com/en/server/latest/install/linux/installing-arcgis-for-server-on-multiple-machines.htm)
* [Tasks to perform after you create a data store](http://server.arcgis.com/en/data-store/latest/install/linux/post-setup-tasks.htm)

ArcGIS Chef cookbook helps to simplify and accelerate HA base ArcGIS Enterprise deployment by automating these steps. To deploy HA base ArcGIS Enterprise you will need:
* ArcGIS Chef Cookbook  v2.2.0 or later;
* Chef-client 12.5.1 or later;
* Setups files for Portal for ArcGIS, ArcGIS for Server, ArcGIS Data Store, and ArcGIS Web Adaptor for Java;
* Authorization files for Portal for ArcGIS and ArcGIS for Server;
* A domain name for the Web GIS site;
* SSL certificate issued to the domain name of the Web GIS site;
* Network load balancer (NLB);
* Highly available file server;
* Two machines that meet ArcGIS for Server and Portal for ArcGIS system requirements (see [Portal for ArcGIS system requirements](http://server.arcgis.com/en/portal/latest/install/linux/portal-for-arcgis-system-requirements.htm) and [ArcGIS for Server system requirements]( http://server.arcgis.com/en/server/latest/install/linux/arcgis-for-server-system-requirements.htm)).

Using Chef-Server to deploy the Web GIS site on multiple machines is recommended but is not strictly required. This workflow describes deploying HA base ArcGIS Enterprise using Chef-Solo without using Chef-Server.

## On Linux

Configure the file server machine:
1. Create ‘arcgis’ user account on the file server machine.
1. Create a network file share (let say "/shared/arcgis/") on the file server machine and give the ‘arcgis’ user account read/write access to the share.
To do so please follow the tutorial described here :
[nfs tutorial](https://www.howtoforge.com/tutorial/setting-up-an-nfs-server-and-client-on-centos-7/)

1. On primary and secondary machines : de-activate firewalld, enable and start iptables.
1. For Portal for ArcGIS open ports 7080, 7443, 7005, 7099, 7199, and 7654 for inbound/outbound communication with the peer machine. 
1. For ArcGIS Server open ports 1098, 4000-4004, 6006, 6080, 6099, and 6443 for inbound/outbound communication with the peer machine. 
1. For ArcGIS Data Store open ports for inbound/outbound communication with the peer machine. Open ports 80 and 443 for inbound traffic from NLB.

Configure the primary Web GIS machine:
1. Install [Linux Chef Client](https://www.chef.io/chef/install/).
1. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to the primary machine.
1. Edit /var/chef/roles/webgis-rhel-ha-primary.json file. 
1. Open a shell console and run ‘chef-solo -j /var/chef/roles/webgis-rhel-ha-primary.json’

Configure the secondary Web GIS machine:
1. Install [Linux Chef Client](https://www.chef.io/chef/install/).
1. Download the [arcgis cookbook](https://github.com/Esri/arcgis-cookbook/releases) to the secondary machine.
1. Edit /var/chef/roles/webgis-rhel-ha-secondary.json file. 
1. Open a shell console and run ‘chef-solo -j /var/chef/roles/webgis-rhel-ha-secondary.json’

Add the machines to your NLB.

NOTE: Configuring ArcGIS Web Adaptor with Portal requires providing the site domain name and actually sends requests to this domain. The domain name typically points to NLB. In some cases NLB does not forward requests to a machine unless the machine is healthy, that is an application-level health-check succeeds, and the machine is not healthy unless it is fully configured and is ready to accept the traffic.

This document describes configuration with two base ArcGIS Enterprise machines (primary and secondary) with server, portal and data store running on each machine. The cookbook could also be used to deploy fully distributed Web GIS configurations with dedicated role for each machine. The role of the machine is defined by the list of recipes specified in the node’s run_list.
