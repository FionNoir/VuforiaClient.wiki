# VuforiaClinet for PHP

**To use the VuforiaClient follow the steps below**

## Usage 
Copy the file VuforiaClient.php to your project.

Change insert your access keys to your target database
```php
<?php
...
const ACCESS_KEY = 'YOUR_TARGET_DATABASE_ACCESS_KEY';
const SECRET_KEY = 'YOUR_TARGET_DATABASE_SECRET_KEY';
...
?>
```

Create a new client.

```php
<?php
include('VuforiaClient.php)

$client = new VuforiaClient();
$vuforiaTargetID = $client->addTarget($uploadPath,$name);
$client->deleteTarget($vuforiaTargetID);

?>
```
