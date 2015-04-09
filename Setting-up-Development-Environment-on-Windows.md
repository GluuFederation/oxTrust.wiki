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