# Upgrading AWS WorkSpaces Client for Windows from Version 2.x to 3.x

Major version upgrade - when running a locked down version of Windows (with regards to Internet Options), a problem now exists where websites need to be white listed, however, Windows does not allows the about:workspaces.exe whitelisting to be added, thus the **upgraded AWS WorkSpace client cannot be started**. 

The only solution I have found is to relax the security policy imposed by Windows Internet Options (quite a lot).

This first animated gif shows the upgrade process and the first start up:

![Part 1](https://github.com/greenaussie/aws_workspace_upgrade_problem/blob/master/animated_gifs/amazon-workspaces-client-upgrade-ux-2020-02-19-part-1.gif)

This second animated gif shows it is not possible to add one of the items which needs to be whitelisted, thus the client cannot be started.

![Part 2](https://github.com/greenaussie/aws_workspace_upgrade_problem/blob/master/animated_gifs/amazon-workspaces-client-upgrade-ux-2020-02-19-part-2.gif)