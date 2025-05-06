# Welcome to the PHP nad NBA_MongoDB wiki!
# Use Postman for testing
----------------------------------
## Repository Structure
```/
├─ config.php       # Database connection
├─ create.php       # Create operations
├─ read.php         # Read operations
├─ update.php       # Update operations
└─ delete.php       # Delete operations
```
---------------------------------------
## **Purpose**
#### MongoDB connection setup and database initialization

# config.php 
```<?php
require 'vendor/autoload.php';

try {
    $client = new MongoDB\Client(
        'mongodb://localhost:27017'
        // For authenticated access:
        // 'mongodb://username:password@localhost:27017/NBA?authSource=admin'
    );
    
    $db = $client->NBA;
    $collection = $db->drafts;
    
} catch (Exception $e) {
    die(json_encode(['error' => 'Database connection failed: ' . $e->getMessage()]));
}
?>
```
----------------------------------
## Prerequisites
1. Install MongoDB PHP driver: pecl install mongodb
2. Install Composer package: composer require mongodb/mongodb
---------------------------------------------------------------
# Documentation
## Endpoint
```POST /create.php```
## MongoDB Operation
```insertOne()```
# create.php
## Code
```<?php
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

// Validation and error handling
$required = ['playerName', 'team', 'position'];
foreach ($required as $field) {
    if (empty($data[$field])) {
        http_response_code(400);
        die(json_encode(['error' => "Missing required field: $field"]));
    }
}

try {
    $result = $collection->insertOne([
        'playerName' => $data['playerName'],
        'team' => $data['team'],
        'position' => $data['position'],
        'createdAt' => new MongoDB\BSON\UTCDateTime()
    ]);
    
    echo json_encode([
        'insertedId' => (string)$result->getInsertedId(),
        'message' => 'Document created successfully'
    ]);
    
} catch (MongoDB\Driver\Exception\Exception $e) {
    http_response_code(500);
    die(json_encode(['error' => $e->getMessage()]));
}
?>
```
------------------------------------------------------
# read.php
## Endpoint
```GET /read.php```

## MongoDB Operations
```find(), findOne()```

## Code:
```<?php
require 'config.php';

$filter = [];
$options = [];

// Example filters
if (isset($_GET['team'])) {
    $filter['team'] = $_GET['team'];
}

try {
    $cursor = $collection->find($filter, $options);
    $documents = [];
    
    foreach ($cursor as $doc) {
        $doc['_id'] = (string)$doc['_id']; // Convert ObjectId to string
        $documents[] = $doc;
    }
    
    echo json_encode($documents);
    
} catch (MongoDB\Driver\Exception\Exception $e) {
    http_response_code(500);
    die(json_encode(['error' => $e->getMessage()]));
}
?>
```
# update.php
## Endpoint
```PUT /update.php```

## MongoDB Operation
```updateOne()```

## Code:
```<?php
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (empty($data['id'])) {
    http_response_code(400);
    die(json_encode(['error' => 'Document ID required']));
}

try {
    $result = $collection->updateOne(
        ['_id' => new MongoDB\BSON\ObjectId($data['id'])],
        ['$set' => $data['updateFields']]
    );
    
    echo json_encode([
        'matchedCount' => $result->getMatchedCount(),
        'modifiedCount' => $result->getModifiedCount()
    ]);
    
} catch (MongoDB\Driver\Exception\Exception $e) {
    http_response_code(500);
    die(json_encode(['error' => $e->getMessage()]));
}
?>
```
------------------------------------------------------
# delete.php
## Endpoint
```DELETE /delete.php```

## MongoDB Operation
```deleteOne()```

Code:
```
<?php
require 'config.php';

$data = json_decode(file_get_contents('php://input'), true);

if (empty($data['id'])) {
    http_response_code(400);
    die(json_encode(['error' => 'Document ID required']));
}

try {
    $result = $collection->deleteOne([
        '_id' => new MongoDB\BSON\ObjectId($data['id'])
    ]);
    
    echo json_encode([
        'deletedCount' => $result->getDeletedCount()
    ]);
    
} catch (MongoDB\Driver\Exception\Exception $e) {
    http_response_code(500);
    die(json_encode(['error' => $e->getMessage()]));
}
?>
```
----------------------------------------------------
# Operations
| **operation** | **Method** | **Example** |
| ------------- | ---------- | ----------- |
| Insert | ```insertOne()``` | ```$collection->insertOne(['name' => 'LeBron'])``` |
| Find | ```find()``` | ```$collection->find(['team' => 'Lakers'])``` |
| Update | ```updateOne()``` | ```$collection->updateOne($filter, $update)``` |
| Delete | ```deleteOne() | ```$collection->deleteOne(['_id' => $id])``` |

----------------------------------------------------
# Common Issues

1. Connection failures - Check MongoDB service status

2. Class not found - Verify PHP MongoDB extension

3. BSON errors - Validate ObjectId formats

4. Write concerns - Check database permissions