## Requirements

1. IDE (Eclipse or Idea)
1. JDK (JDK 1.6 plus, 7 is preffered)
1. Opendj 2.6 
1. maven 3
1. lombok plugin and jar file
1. oxauth 

## Setting up Open DJ
Open DJ is the primary data source for oxTrust. It is very important to note that oxTrust strongly depends on oxauth for authentication and session management. 

When you download open dj zip file. Just extract opendj.verion.zip to your local hard disk and then have a look at the content of the directory. Three folders are more important for us in opendj distribution

1. /bat
1. /db
1. /config
1. /setup.bat

double click on setup.bat file it will open setup wizard which walks you through setting up opendj. Three things are important while setting up.

* baseDNs=o=gluu
* bindDN=cn=directory manager
* bindPassword=password

It is important to understand that oxTrust expect a specific schema present in open dj to run properly. Although there is a configuration to build required configuration in open dj if not found

createLdapConfigurationEntryIfNotExist=true

but it did not work for me so far. 

So I would recommend to copy a pre-configured open DJ from any installation. I would propose that we should have one copy of preconfigured open dj zip file inside our git repository so that we can just mention in the wiki to download the opendj zip file, extract and run it. We would mention what configuration it carries. so no need to setup manually. 

When you have a configured opendj instance then go to /bat folder and double click on control-panel.bat. This will open swing based interface for opendj content management. It is ldap browser and you can see all the entries in your opendj instance by clicking Manage Entries. You will see glu/appliance/appliance instance id.../configuration

I will upload preconfigured opendj zip file and will provide link here.

## Setting up Maven
you can download maven zip file from 
http://mirror.olnevhost.net/pub/apache/maven/maven-3/3.3.1/binaries/apache-maven-3.3.1-bin.tar.gz
and configure your IDE e.g. Eclipse Luna with maven 3

cont...