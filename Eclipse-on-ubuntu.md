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

(NOTE: next section is only if you do not already have git installed on your machine)
also the commands are specific to ubuntu

Installed git using <br>
sudo apt-get install git <br>
git --version <br>
git version 1.9.1 <br>
Select all packages
Eclipse will need to restart (note you may need to reinstall the egit software for each user) <br>

Once egit is installed you should see Git as a pull-down option under the <br>
File> Import> Choose Import Source > Git> Clone URL

The Egit user's guide is: https://wiki.eclipse.org/EGit/User_Guide#Getting_Started <br>

Local Desitination:
Configure the local storage location for VERDI
/home/lizadams/git/VERDI
Initial branch: master<br>
Configuration: Remote name: origin<br>
(Note I didn't check the box for Clone submodules..)

Source Git Repository<br>
Enter the location of the source repository<br>
URL: https://github.com/CEMPD/VERDI.git<br>
Host: github.com<br>
Repository Path: /CEMPD/VERDI.git<br>
Need username and password<br>

Branches of https://github.com/CEMPD/VERDI.git<br>
Shapefiles<br>
master<br>
verdi_1.6<br>
verdi_1.6_v1<br>

Import projects from folder (option selected by default was *Detect and configure nested projects under the given location) - Then clicked finish<br>

The finish button didn't seem to work, but I could see that git had obtained the VERDI code and placed it under:<br>
/home/lizadams/git/VERDI<br>
I then went to Eclipse>File>Import>Git>Projects from Git> Existing Local Repository<br>
Then used Import Existing Eclipse Projects from the top Working Directory Level<br>
The VERDI application was downloaded from CMAS Center and is located under the <br>
/home/lizadams/apps/VERDI_1.5 directory<br>
<br>
The eclipse working directory for VERDI is under /home/lizadams/git/VERDI<br>
Change directories to the eclipse working directory<br>
To switch between branches, use the following at the command line<br>

git checkout Shapefiles | to change to the Shapefiles branch<br>
git checkout master     | to change to the master branch<br>

Then, once you are back in eclipse use the command File> Refresh <br>
to refresh the code within eclipse so that it points to the Shapefile Branch. <br>

When using ant to build a version to run outside of eclipse, it will build the code under /home/lizadams/VERDI_1.6 <br>
and put the tar.gz file under /home/lizadams/verdi_install<br>

For help on using Egit:<br>
http://www.vogella.com/tutorials/EclipseGit/article.html<br>

Clone the repository and then create a new branch:<br>

https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches