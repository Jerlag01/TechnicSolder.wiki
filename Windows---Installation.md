So the installation from solder on windows is as good as the same as on linux.

Begin opening Git for windows again.
Go to following path:
> c:\inetpub\wwwroot

Then copy the git repository from solder using following command:
> git clone https://github.com/TechnicPack/TechnicSolder.git

Next step is to go in the folder TechnicSolder. The folder was just created while you copied the repository.
Using:
> cd TechnicSolder

Run 
> composer install --no-dev --no-interaction

You'll probably get a few errors in the beginning, just run the command again but now without "--no-dev --no-interaction"

We'll now continue to the [Configuration](https://github.com/Jerlag01/TechnicSolder/wiki/Windows---Configuration)