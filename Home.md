# VuforiaClinet for PHP

**To use the VuforiaClient follow the steps below**

## Usage 
Copy the file VuforiaClient.php to your project.

```php
<?php
include('VuforiaClient.php)

$client = new VuforiaClient();
$vuforiaTargetID = $client->addTarget($uploadPath,$name);
$client->deleteTarget($vuforiaTargetID);

?>
```
