[Back to Playbook Contents](https://github.com/NorthBridge/northbridge-android-community/wiki/_pages)

Most NorthBridge projects manage artifacts like this:

**Code**

[repo-name-community](https://github.com/NorthBridge) - The community repository forks -ship. All development is done against branches on this repository. Pull requests from branch to master should always be reviewed. Master is always deployable code. Continuous Integration runs against master on this repo.

[repo-name-ship](https://github.com/kdflint) - This repository holds ship-ready code, pulled from -community. (This repo. is private and has managers appointed to oversee pulls from -community.) 

**Issues**

The [issues list](https://github.com/NorthBridge/northbridge-android-community/issues?state=open) for the -community code repositories hold the project backlog and is the system of record for all project enhancements and defects.

**Reference**

Over time we will continue to reference [this excellent article](http://scottchacon.com/2011/08/31/github-flow.html) in crafting our source control management.
