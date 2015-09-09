I am using a chrome book that runs ubuntu.
To get eclipse installed I used the following commands:

sudo apt-get install openjdk-7-jdk
sudo apt-get install openjdk-7-jre
sudo apt-get install eclipse

The versions that ended up on the machine were:
java -version ; java version 1.7.0_79
javac -version ; javac 1.7.0_79
eclipse version 3.8

Install egit using Eclipse Marketplace using:
In eclipse, used the Help> Install New Software > 
Available Software
Work with: 
http://download.eclipse.org/egit/updates
Select all packages
Eclipse will need to restart (note you may need to reinstall the egit software for each user)

Once egit is installed you should see Git as a pull-down option under the 
File> Import> Choose Import Source

The Egit user's guide is: https://wiki.eclipse.org/EGit/User_Guide#Getting_Started
