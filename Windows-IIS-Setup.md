This is the same as any other site that you ever created inside IIS.

Select "Create Website"

Fill in all the details that are asked.
For the default path you type:
> C:\inetpub\wwwroot\TechnicSolder\public

Be sure that you selected the public directory. if you stop in TechnicSolder then it will give you
a 403 error (No permission).

As host name you will have to fill in the same as the url during the configuration.

If that is done, then finish the setup, your website will start immediatly and should be browsable.

**DON'T FORGET TO PUT /index.php BEHIND YOUR SOLDER URL**
(this can also be done using the url rewrite module from IIS by defining a rule that says to look at: http://yourdomainname.example/index.php

IIS doesn't like the rewrites that laravel uses.