Before you begin with even trying to install Solder on your webserver read this slowly and carefull.

Check if you have PHP 5.6 or higher installed and configured in your IIS manager (can be installed using the web platform installer from IIS).

Next thing we need to do is installing git for windows: http://gitforwindows.org/
Follow the install instructions and all should be fine.

To almost end with the needed software we'll have to get composer using the installer:
https://getcomposer.org/Composer-Setup.exe

When is that all done, open git.
The program you previously had to install and execute following command:

> composer global require "laravel/installer=~1.1"

This will install Laravel on your windows machine.

If that is all done then we can go to the next part [Installation](https://github.com/Jerlag01/TechnicSolder/wiki/Windows---Installation)

