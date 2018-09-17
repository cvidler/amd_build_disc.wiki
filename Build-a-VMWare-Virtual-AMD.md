# Building Virtual AMDs

When using VMWare Workstation to build a virtual AMD, do NOT load the ISO using the new virtual machine wizard, the wizard will load it's own kickstart script to install RHEL/CentOS and it will fail, as the build disc isn't a complete image of RHEL/CentOS and dependencies the wizard tries to install are not present.

Skip the wizard part, and add the ISO manually before you start the VM,  that means the build disc will use it's own kickstart and work properly.

![](http://i.imgur.com/qNmgzj2.png)
![](http://i.imgur.com/v5myI5X.png)