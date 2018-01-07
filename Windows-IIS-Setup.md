This is the same if any other site that you ever created inside IIS.

Select "Create Website"

Fill in all the details that are asked.
For the default path you type:
> C:\inetpub\wwwroot\TechnicSolder\public

Be sure that you selected the public directory. if you stop in TechnicSolder then it will give you
a 403 error (No permission).

As host name you will have to fill in the same as the url during the configuration.

If that is done, the finish the setup, your website will start immediatly and should be browsable.

**DON'T FOR GET TO PUT /index.php BEHIND YOUR SOLDER URL**

IIS doesn't like the rewrite that solder standards uses.
I'm finding out how to use configurate it.