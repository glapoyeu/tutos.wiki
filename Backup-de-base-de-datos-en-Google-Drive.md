# Laravel — Backup database to your Google Drive
Backups are important, period. You will be needing these once your server or server provider suddenly dies. In this tutorial I will cover how to setup Google Drive backup, with Spatie’s backup package, Googles Flysystem and Laravel.
## Requirements
* Laravel installation
* Google Drive storage
* Mysql dump application installed
* Basic knowledge about PHP and setting up packages in Laravel


## Installation
We’ll start with installing Spatie’s backup package:

`$ composer require spatie/laravel-backup`

If you have auto-discover of or an older Laravel version, register the service provider your self in the config/app.php:

```
'providers' => [
	... 
	Spatie\Backup\BackupServiceProvider::class
	]
```

Publish the config file:

`$ php artisan vendor:publish --provider="Spatie\Backup\BackupServiceProvider"`

Schedule it in commands kernel:
```
// Backups (to Google Drive)
$schedule->command('backup:clean')->dailyAt('01:30');
$schedule->command('backup:run --only-db')->dailyAt('01:35');
```
Open up the app/backup.php and change the driver to use google’s driver:
```
'disks' => [
    'google',                
    'local',             
],
```
Install the Flysystem adapter for Google Drive:  
`$ composer require nao-pon/flysystem-google-drive:~1.1`

Create a new service provider that provides the filesystem driver:  
`$ php artisan make:provider GoogleDriveServiceProvider`

Then inside the `boot()` method add the google driver for the filesystem:  
```
\Storage::extend('google', function ($app, $config) {
    $client = new \Google_Client();
    $client->setClientId($config['clientId']);
    $client->setClientSecret($config['clientSecret']);
    $client->refreshToken($config['refreshToken']);
    $service = new \Google_Service_Drive($client);
    $adapter = new \Hypweb\Flysystem\GoogleDrive\GoogleDriveAdapter($service, $config['folderId']);
    return new \League\Flysystem\Filesystem($adapter);
});
```
Register the `GoogleDriveServiceProvider` provider inside your `config/app.php` file.

Add the storage disk to your `config/filesystems.php`
```
return [
  
    // ...
    
    'disks' => [
        
        // ...
        
        'google' => [
            'driver' => 'google',
            'clientId' => env('GOOGLE_DRIVE_CLIENT_ID'),
            'clientSecret' => env('GOOGLE_DRIVE_CLIENT_SECRET'),
            'refreshToken' => env('GOOGLE_DRIVE_REFRESH_TOKEN'),
            'folderId' => env('GOOGLE_DRIVE_FOLDER_ID'),
        ],
        
        // ...
        
    ],
    
    // ...
];
```
Update your `.env` file:
```
GOOGLE_DRIVE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_DRIVE_CLIENT_SECRET=xxx
GOOGLE_DRIVE_REFRESH_TOKEN=xxx
GOOGLE_DRIVE_FOLDER_ID=null
```

## Get Google credentials

Getting these variables will require us to create an application in Google, this is not that hard.
Go to the google console: [https://console.developers.google.com/](URL "https://console.developers.google.com/")
We will first have to get a Client ID and client secret.
Start by creating a new project at the dropdown at the top:

![1](uploads/7f3bab3ef8c28a8960414b7214f03c42/1.PNG)

After you enter a name, it takes a few seconds before the project is successfully created on the server.
Make sure you have the project selected at the top.
Then go to Library and click on “Drive API” under “Google Apps APIs”:

![1](uploads/2cd14680584496e06a85b490c48b5de6/1.PNG)

And then enable the Google Drive API.
Then, go to “Credentials” and click on the tab “OAuth Consent Screen”. Fill in a “Product name shown to users” and Save it. Don’t worry about the other fields, you can leave these blank as they are not required for this tutorial.

![1](uploads/f3985598a5e3be87b91bbe670c3965e6/1.PNG)

Then go back to Credentials, click the button that says “Create Credentials” and select “OAuth Client ID”.

![1](uploads/4f30b284e372a8f97594b80da3981f30/1.PNG)

Choose “Web Application” and give it a name.
Enter your “Authorized redirect URIs”, preferably your test URL (http://mysite.dev) and your production URL (https://mysite.com) — or create a separate production key later.  
**Also add https://developers.google.com/oauthplayground temporarily, because you will need to use that in the next step.**

![1](uploads/1ac5ae9a887c30080d478275ba474281/1.PNG)

**Click Create and take note of your Client ID and Client Secret.**  
Now head to https://developers.google.com/oauthplayground.  
**Make sure you added this URL to your Authorized redirect URIs in the previous step.**  
In the top right corner, click the settings icon, check “Use your own OAuth credentials” and paste your Client ID and Client Secret.

![1](uploads/ca688e93e84c4e91e0e42ab5b86883f0/1.PNG)

In step 1 on the left, scroll to “Drive API v3”, expand it and check each of the scopes.  

![1](uploads/72d2771236bf4d4091e1758cb8ad679a/1.PNG)

Click “Authorize APIs” and allow access to your account when prompted.  
When you get to step 2, check “Auto-refresh the token before it expires” and click “Exchange authorization code for tokens”.  

![1](uploads/c69726a1d8ad27dae5f703543c044bed/1.PNG)  

When you get to step 3, click on step 2 again and you should see your refresh token.  
![1](uploads/c45d452929135403ef04be2a28cd3394/1.PNG)  

Add this refresh token to your .env file under:  
**GOOGLE_DRIVE_REFRESH_TOKEN**  
**Getting the folder ID in Google Drive where to store too**
If you want to store files in your Google Drive root directory, then the folder ID can be `null`. Else go into your Drive and create a folder.  
Because Google Drive allows for duplicate names, it identifies each file and folder with a unique ID. If you open your folder, you will see the Folder ID in the URL.

![1](uploads/96079d46f73c09f542a68653ee611e8c/1.PNG)

You can add this URL in your `.env` file under the **GOOGLE_DRIVE_FOLDER_ID** variable. As said before, if you do not enter a ID it will store to the root.  
Now lets check to see if it actually works, run this command to see if it worked:  

`backup:run --only-db`  

Thats it, you should now have automatic backups to your Google Drive in combination with the backup package from Spatie, and the Flysystem driver from Google. This will look like this:  

![1](uploads/655912ec91e0bdf77b23a22bde0dd93b/1.PNG)  

## Cronjob for automatic backups

File `app/Console/Kernel.php` see:  

```
protected function schedule(Schedule $schedule)
    {
        // Backups (to Google Drive)
        $schedule->command('backup:run --only-db')->cron('*/20 06-22 * * *');
    }
```  
The database backup runs every 20 minutes between 6:00 AM and 10 PM.  

### Enter your server via console and do the following

Now we are going to create a scheduled task on the linux server by running the following `script.sh`. and save it in `usr/bin `. 

```
#!/bin/sh
cd /var/www/html/your_app
php artisan schedule:run 2>/dev/null
```
The first line indicates that it is a bash shell script, the second line is the application directory and the third line is the Laravel task execution command.  Finally, if the script fails, it will send the errors to `/dev/null`

Give permission 700  

`#> chmod 700 usr/bin/script.sh`  

Verify the permissions  

```
#> ls -l script.sh
-rwx------ 1 root root 0 Jul  20 09:30 script.sh
```

The "x" in the owner's permission group (rwx) indicates that it can be executed.  

### Work with crontab

>  Example for Linux server ubuntu 16.04
Check if cron is running  

`#> systemctl status cron`

If it is running we continue but verify the installation and configuration of cron in linux ubuntu 
 
[Install cron ubuntu 16.04](https://www.howtoinstall.co/es/ubuntu/xenial/cron "Install cron ubuntu 16.04") 
 
[Configurar crontab ubuntu 16.04](https://lists.ubuntu.com/archives/ubuntu-es/2016-June/053348.html "Configurar crontab ubuntu 16.04")

If the service was not configured to start from the beginning, it would be enough to add it with the command

`#> chkconfig --level 35 crond on`

Directly generate the crontab file for the `root `user with the command:

`$> crontab -e`  

And add the following line in the open cron file  

`*/20 06-22 * * * /usr/bin/script.sh`

Finally restart the cron service

`#> systemctl restart cron`

Summarizing the above and considering other crontab options:  

```
$> crontab file.cron (set the file.cron as the user's crontab)
$> crontab -e           (will open the preset editor where you can create or edit the crontab file)   
$> crontab -l           (list the user's current crontab, their cron tasks)
$> crontab -r           (delete the user's current crontab)
```

## Resolving possible errors  

If you encounter an error “File not found” you might want to set the name to a empty string inside the backup configuration file.  

`config/backup.php`  

```
'name' => env('GOOGLE_DRIVE_FOLDER_ID', ''),
```

## Errors and solutions

### Solution mysqldump  
On file `.env` add enviroment variable  

`MYSQLDUMP_PATH=C:\xampp\mysql\bin` // This environment variable must be changed in the production or test environment  

And `config/database.php` on connections list for your selected connection add the keys `dump_command_path` and set value from environment variable `MYSQLDUMP_PATH`, `dump_command_timeout` and set timeout on minutes or seconds and set value true this key `dump_using_single_transaction`  

Code result

```
'mysql' => [
   'dump_command_path' => env('MYSQLDUMP_PATH'), // only the path, so without 'mysqldump' or 'pg_dump'
   'dump_command_timeout' => 60 * 5, // 5 minute timeout
   'dump_using_single_transaction' => true, // perform dump using a s
```

### Solution folder id to drive
#### Error
When I run `php artisan backup:run` I get the following error:  

```
{
    "error": {
         "errors": [
             {
                 "domain": "global",
                 "reason": "notFound",
                 "message": "File not found: .",
                 "locationType": "parameter",
                 "location": "fileId"
            }
        ],
        "code": 404,
        "message": "File not found: ."
    }
}
```

#### Solution

It's was set at the default which is `'name' => env('APP_URL')`,  
The value in the `.env `file was `APP_URL=http://localhost`  

I changed this to the FQDN of my server which is an Authorized redirect URI listed in the google drive api for my app.  

Change value `APP_URL`to `GOOGLE_DRIVE_FOLDER_ID` on file `laravel-backup.php from` name to monitor backups  

Code result from file `laravel-backup.php`
```
<?php

return [

    'backup' => [

        /*
         * The name of this application. You can use this name to monitor
         * the backups.
         */
        'name' => env('GOOGLE_DRIVE_FOLDER_ID'),
        ...
```
## Notifications on mail when backup has failed

On file `laravel-backup.php` configure the mail receive notifications.  

```
'events' => [
            'whenBackupWasSuccessful'     => ['log'],
            'whenCleanupWasSuccessful'    => ['log'],
            'whenHealthyBackupWasFound'   => ['log'],
            'whenBackupHasFailed'         => ['log', 'mail'],
            'whenCleanupHasFailed'        => ['log', 'mail'],
            'whenUnhealthyBackupWasFound' => ['log', 'mail'],
        ],

        /*
         * Here you can specify how emails should be sent.
         */
        'mail' => [
            'from' => 'mail@mail.com',
            'to' => 'mailreceive@mail.com',
        ],
```

## Resources and special thanks

[Dennis Smink](https://medium.com/@dennissmink/laravel-backup-database-to-your-google-drive-f4728a2b74bd "Special thanks")  

[Package Official](https://github.com/spatie/laravel-backup "Package Official")

[Documentation Official](https://docs.spatie.be/laravel-backup/v3/ "Documentation official")

[Error file not found](https://github.com/spatie/laravel-backup/issues/468 "Error folder not found")

[Mysql dump on connections"](https://github.com/spatie/laravel-backup/issues/390 "Mysql dump on connections")

[Basic cron manual](https://www.linuxtotal.com.mx/?cont=info_admon_006 "Basic cron manual")


