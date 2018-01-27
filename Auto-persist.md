# Auto-persist
The standard behaviour of the persistence manager is to automatically persist objects fetched by the __fetch__ or __query__ method. If there are a lot of those objects which will not be altered, this behaviour leads to a lot of unnecassary writes to the database. For this reason the query and fetch methods have a second parameter, which is optional and can prevent the auto persist.

## Example

```php
<?php
$resultSet = $pm->query('get Author name = "Mr Satan"');
$person = $resultSet->first();
$person->setName("Piccolo");

// this commit leads to a renaming of the fetched author
$pm->commit();
```

Implying a database with only one author named "Mr Satan", the previous code would lead to a renaming of the author in the database. This is because the __query__ method automatically persists all fetched objects.

The following code shows the same case without auto-commit. This leads to an untouched author in the database.

```php
<?php
$resultSet = $pm->query('get Author name = "Mr Satan"', false);
$person = $resultSet->first();
$person->setName("Piccolo");

// this commit leaves the fetched author untouched in the database
$pm->commit();
```

## Unpersist
One can also manually unpersist a single object by calling the __unpersist__ method of the persistance manager:

```php
<?php
$resultSet = $pm->query('get Author name = "Mr Satan"');
$person = $resultSet->first();
$person->setName("Piccolo");

$pm->unpersist($person);

// this commit leaves the fetched author untouched in the database
$pm->commit();
```

