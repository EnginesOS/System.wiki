Today is the first anniversary of our first commit of the Engines System to Github. We celebrating the occasion with a release of a preview version.


### Abstract
Engines is a managed system of containerised applications and services utilizing Docker, the system is managed through a fully featured Rails based web front end. Application container images are built locally from public and or private blueprints, the containers are ephemeral and are linked to services as specified in the engines blueprint. The aim of Engines is to provide non technical end users the ability to launch a machine (VM or BM) and install a collection of business and/or personal servers on it with the same ease that a tablet user adds applications, but with a finer grain of control on data access and sharing.

### Engine OS provides
<li>End users with the ability to select and install engines from a gallery
<li>End users access to open source solutions without ever seeing a command line
<li>Developers direct access to end users
<li>End users the freedom to mix and match solutions with isolated and shared data in a single environment on a single bill.
<li>End users complete total control of their data
<li>End users choice of jurisdictions where they host
<p>
In the coming weeks we will be releasing more details, in the form of youtube videos, tech notes, manuals, how to guides, in time for our Beta release.
<p>
For further details
Our web site http://www.engines.onl/

<p>

## How to install 
[Installation Howto](https://github.com/EnginesOS/EnginesInstaller/wiki/How-to-Install-Engines)<br>
[Install at AWS](https://github.com/EnginesOS/System/wiki/AWS-Installation) <br>
## Configuration
### DNS
 On the first run wizard you will need to fill in a default domain and DNS hosting type, there are three main ways DNS can be configured.<br>
 <i>Do not use a .local suffix for the default domain. </i>
 <br>
 <br>
 <b>Private</b>
  This will setup up a DNS zone hosted on the engines server for the default domain with records published using the engines server LAN IP address.<br>
  To access the engines system you will need to set your workstations DNS server to the engines server. 
  <br>
  <br>
 <b>Public - hosted Externally</b>
  Set the default domain in the first run wizard as some.domain.name
  You will need to add the following DNS records <br>
   <pre>
   some.domain.name.	A  the_external_ip_address_of_engines_server
   *.some.domain.name.	A  the_external_ip_address_of_engines_server
  </pre>

   You may wish to set TTLs<br>
   some.domain.name. does not need to be a top level domain as in mycompany.com, but can engines.mycompany.com even engines.testing.mycompany.com as in
   <br>  
   <pre>
   engines.testing.mycompany.com.	A  the_external_ip_address_of_engines_server
   *.engines.testing.mycompany.com.	A  the_external_ip_address_of_engines_server
  </pre> 
  
 <br> 
 <br>
 Web access to engines and services (where applicable) is then through hostname.some.domain.name  in the example above mgmt.engines.testing.mycompany.com
 <br>
 <br>
 <b>Public - Self Hosted</b>
  Not recommended for anything other that testing purposes, when set engines creates and publishes the above DNS entries as an authoritive server on the public ip address of the engines server
  <p>
  You can change these latter and add additional domains through the management application and mix types.
  <br>
  <br>
  <strong>Comming soon</strong><br>
  Dynamic DNS provider support<br>
  <strong>Future</strong><br>
  Zeroconf domains<br>
### Networking and port forwards

If you are installing Engines remotely you will need atleast port 10443 publicly acessible to access the management interface<br>

 <b>RequiredPorts</b>
 <li>Management Interface 10443/TCP
 <li>Webpages hosted 80,443/TCP
 
 <b>Optional Ports</b>
 <li>FTP Ports 989,990/TCP
 <li>Email 25,465,993,995/TCP
 <li>DNS 53/UDP
 <li>VPN 1194/TCP+UDP
 <li>ssh to mgmt 828
 <li>ssh to host 22
 

