# VuforiaClinet for PHP

**To use the VuforiaClient follow the steps below**

## Usage 
1.) Copy the file vuforiaclient.php to your project.

2.) Change your access keys to your target database
```php
<?php
class VuforiaClient {
   ...
   const ACCESS_KEY = 'YOUR_TARGET_DATABASE_ACCESS_KEY';
   const SECRET_KEY = 'YOUR_TARGET_DATABASE_SECRET_KEY';
   ...
?>
```

3.) Create a new client.

```php
<?php
include('vuforiaclient.php)

$client = new VuforiaClient();

// add a target to database.
$vuforiaTargetID = $client->addTarget('../content/images/','myimage.jpg');

// delete the target from database.
$client->deleteTarget($vuforiaTargetID);

?>
```

## PHP lower than 5.3

Use the following code to create a timestamp
```php
<?php
// for PHP lower v5.3 use.
$dateTime = $date->format('U');
?>
```

instead of
```php
<?php
$dateTime = $date->getTimestamp();
?>
```   