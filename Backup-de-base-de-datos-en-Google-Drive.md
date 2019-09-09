![logo](uploads/cea5b8f48067d4ee60b006fdd70e55fa/logo.png)# Laravel — Backup database to your Google Drive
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