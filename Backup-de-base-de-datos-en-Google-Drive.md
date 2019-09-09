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

`'providers' => [<br>
     ...
     Spatie\Backup\BackupServiceProvider::class
]`

