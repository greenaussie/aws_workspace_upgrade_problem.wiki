# Upgrading AWS WorkSpaces Client for Windows from Version 2.x to 3.8

Major version upgrade - when running a locked down version of Windows (with regards to Internet Options), a problem now exists where websites need to be white listed, however, Windows does not allows the about:workspaces.exe whitelisting to be added, thus the **upgraded AWS WorkSpace client cannot be started**. 

The only solution I have found is to relax the security policy imposed by Windows Internet Options (quite a lot).

This first animated gif shows the upgrade process and the first start:

This seconds animated gif shows it is not possible to add one of the items which needs to be whitelisted, thus the client cannot be started.