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

