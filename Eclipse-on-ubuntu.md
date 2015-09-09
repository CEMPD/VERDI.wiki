I am using a chrome book that runs ubuntu.<br>
To get eclipse installed I used the following commands:<br>

sudo apt-get install openjdk-7-jdk <br>
sudo apt-get install openjdk-7-jre <br>
sudo apt-get install eclipse <br>

The versions that ended up on the machine were:<br>
java -version ; java version 1.7.0_79 <br>
javac -version ; javac 1.7.0_79       <br>
eclipse version 3.8                   <br>

Install egit using Eclipse Marketplace using: <br>
In eclipse, used the Help> Install New Software >  <br>
Available Software <br>
Work with: <br>
http://download.eclipse.org/egit/updates <br>

Installed git using <br>
sudo apt-get install git <br>
git --version <br>
git version 1.9.1 <br>
Select all packages
Eclipse will need to restart (note you may need to reinstall the egit software for each user) <br>

Once egit is installed you should see Git as a pull-down option under the <br>
File> Import> Choose Import Source <br>

The Egit user's guide is: https://wiki.eclipse.org/EGit/User_Guide#Getting_Started <br>
