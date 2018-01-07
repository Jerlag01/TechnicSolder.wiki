**Initial Configuration**

`app/config/solder.php` has 3 values that need to be filled in:

`repo_location`: This points to the location of your repo files either locally or remotely. If your Solder install is on the same box as your mod repository, you can fill in the absolute path to those files. This will greatly increase the speed in which md5's are calculated for your database. If your mod repository is hosted elsewhere, you can simply put the web accessible URL in for this value. Make sure to include a trailing slash in both cases.

`mirror_url`: The mirror url is the web accessible url to your mod repository. If you are using a URL for repo_location you can just fill in the same value here.

`md5filetimeout`: This is the amount of time Solder will wait before giving up trying to calculate the MD5 checksum.

`app/config/database.php` is set to sqlite as default and pointed at a pre-migrated sqlite d file for out-of-box setup.


`app/config/app.php has` a few values that will need to be adjusted:

`debug`: This enables the Laravel debugger for development purposes. Default is false

`url`: This is the public facing URL of your Solder application and is used by the application when auto-building URLs in the API and throughout the application. Default is http://solder.app:8000

`timezone`: Sets the timezone for PHP date and date-time functions. Default is EST

`key`: Is used by Solder for encrypting passwords, etc. This is auto-generated on composer install.

Platform API Keys are now handled through the application itself. See "Configure Solder -> API Key Management"

[app.php example](https://pastebin.com/mRFANAqd)

[database.php example](https://pastebin.com/yS815BxX)

[solder.php example](https://pastebin.com/wkgrfR0Z)

**Database Configuration**

Solder is set to use sqlite by default right out of the box. If you wish to use a different data store provider, modify the settings located in your `app/config/database.php` file.

Its very easy to switch between data stores. You can do so by changing the 'default' key to the key from the array under "Database Connections"

[MySQL example](https://github.com/Jerlag01/TechnicSolder/wiki/MySQL-example)

[SQLite exaple](https://github.com/Jerlag01/TechnicSolder/wiki/SQLite-example)

Once your data store connection is setup and working, Solder has a built in migration tool that that creates all of the required tables and data required to get Solder up and running.

`migrate::install` - sets up the initial migration table that keeps track of changes made to your data store structure. You will only execute this command once during initial data store setup.

`migrate` - creates the tables and data based on what is defined in the migration table. As Solder updates and changes, you will use this command to pull in any changes made to Solder tables/data structure.

[database.php example](https://pastebin.com/yS815BxX)

Next step is the website creation itself: [IIS Setup](https://github.com/Jerlag01/TechnicSolder/wiki/Windows-IIS-Setup)