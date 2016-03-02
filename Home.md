Welcome to the autopatch wiki!

#Introduction
autopatch will help you to copy files in your patches to site-packages path.

#Structure
The directory structure of autopatch is as follows:
autopatch

-backup

-patches

__init__.py

#How to use
What you need to do is put your patches in "patches" folder, and run "# python __init__.py"


when run it, it will do following things:
Validate if patches conflict with each other.


Backup your code of service which you want to patch, like "copy -rf /usr/lib64/python2.6/site-package/nova .../autopatch/backup".


Copy files in your patches to site-packages folder, like "copy -rf <YOUR_PATCH> /usr/lib64/python2.6/site-package/"

