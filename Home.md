Welcome to the autopatch wiki!

#Introduction
autopatch will help you to copy files in your patches to site-packages path.

#Structure
The directory structure of autopatch is as follows:
autopatch
-backup
-patches
____init____.py

#How to use
What you need to do is put your patches in "patches" folder, and run "# python ____init____.py"


when run it, it will do following things:
1. Validate if patches conflict with each other.
2. Backup your code of service which you want to patch, like "copy -rf /usr/lib64/python2.6/site-package/nova .../autopatch/backup".
3. Copy files in your patches to site-packages folder, like "copy -rf <YOUR_PATCH> /usr/lib64/python2.6/site-package/"

