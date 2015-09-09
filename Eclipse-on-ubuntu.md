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

Local Desitination:
Configure the local storage location for VERDI
/home/lizadams/git/VERDI
Initial branch: master
Configureation: Remote name: origin
(Note I didn't check the box for Clone submodules..)

Source Git Repository
Enter the location of the source repository
URL: https://github.com/CEMPD/VERDI.git
Host: github.com
Repository Path: /CEMPD/VERDI.git
Need username and password

Branches of https://github.com/CEMPD/VERDI.git
master
verdi_1.6
verdi_1.6_v1

Import projects from folder (option selected by default was *Detect and configure nested projects under the given location) - Then clicked finish

The finish button didn't seem to work, but I could see that git had obtained the VERDI code and placed it under:
/home/lizadams/git/VERDI
I then went to Eclipse>File>Import>Git>Projects from Git> Existing Local Repository
Then used Import Existing Eclipse Projects from the top Working Directory Level

For help on using Egit:
http://www.vogella.com/tutorials/EclipseGit/article.html

Clone the repository and then create a new branch:

https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches