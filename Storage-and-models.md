# Storage and Models

Base storage assumes that you will use MongoDB. In fact, Base's storage architecture only supports MongoDB. If you need to use different database, you can plug your favourite ODM or use PDO.

In Base, you will have Models and Stores.

* A **Model** maps a document inside a collection and defines the properties you want to see in your documents, along with the name of the collection in which you will store this document.
* A **Store** holds the logic that will allow you to save, retrieve and remove documents from your collections. You can create and extend stores in order to perform advanced tasks.

## How Storage works
To create a store, extend from `BaseStore`. At its simplest form, you will only need to specify the collection and model that will interact with the store.

```php
<?hh
class AddressBookStore extends BaseStore {
  const string COLLECTION = 'address_book';
  const string MODEL = AddressBookModel::class;
}
```

Stores will return objects of `MODEL` type. `BaseStore` implements the following methods:

### `find`

```php
BaseStore::find(array $query): Generator
```
Returns a `Generator` of objects of type `MODEL` for the query you specified.

### `findById`

```php
BaseStore::findById(MongoId $id): ?BaseModel
```

Returns an object of type `MODEL` representing a document with MongoId `$id` in the `COLLECTION` you specified.

Returns `NULL` if the object was not found.

### `findOne`

```php
BaseStore::findOne(array $query): ?BaseModel
```

Similar to `BaseStore::find()`, except that returns the first document in the collection, or returns `NULL` if no documents match `$query`.

### `count`

```php
BaseStore::count(array $query): int
```
Returns the number of documents that match `$query`.

### `remove`
```php
BaseStore::remove(BaseModel $item): bool
```

Removes a document from `COLLECTION`.

### `removeWhere`
```php
BaseStore::removeWhere(array $query): bool
```
Removes from `COLLECTION` any document that matches `$query`.

### `removeById`

```php
BaseStore::removeById(MongoId $id): bool
```

Removes from `COLLECTION` any document that matches the `_id` you specified.

### `save`
```php
BaseStore::save(BaseModel &$item): bool
```

Inserts or updates `$item`.

* If `$item->_id === NULL`, the document will be saved into your collection. Otherwise, it will be updated.

Notice that if you created a new model, a new `MongoId` will be preallocated and copied to your model.

### `mapReduce`

```php
BaseStore::mapReduce(MongoCode $map, MongoCode $reduce, ?array $query = null, array $config = null): ?array
```

There is basic support for MapReduce. Create Javascript file into a `mongo_functions` in your projects, then pass their file names (without the `.js` extension) to load and process them as your map/reduce functions.

`$query` and `$config` allow you to specify a query and configuration options as per MongoDB's documentation.

```php
// This snippet assumes there are two files:
// mongo_functions/function_name.map.js
// mongo_functions/function_name.reduce.js

// MongoFn returns a MongoCode object
$map_function = MongoFn::get('function_name.map'), $reduce_function = MongoFn:get('function_name');

$result = AddressBookStore::mapReduce($map_function, $reduce_function);
```

### `aggregate`

```php
BaseStore::aggregate(BaseAggregation $aggregation): array
```

Returns the result of your `$aggregation` by using MongoDB's aggregation framework.

## How Models work
When you create a model, you will extend from `BaseModel`. Defining a model is quite straightforward; you only need to declare fields and collections.

* Declare your fields as `public` properties. Assign default values if needed. Nullable types will default to `NULL`.
* Define a `const string COLLECTION` to your collection name.

Suppose you need to create an address book; your `AddressBookModel` will likely look like this:

```php
<?hh
class AddressBookModel extends BaseModel {
  const string COLLECTION = 'address_book';
  public string $first_name;
  public string $last_name;
  public string $phone;
}
```

Models will ensure that you only set and get the fields you defined. To make things easier, `BaseModel` always defines a `MongoId $_id` field so you do not have to explicitly define it.

### Helper functions

Use `mid()` to ensure that a value is casted into a `MongoId`. `BaseParam` also has a `MongoIdType` that allows you to safely convert request parameters into valid `MongoId`s and to invariant if a wrong type is supplied.

```php
class QueryStringToMongoIdController 
  extends BaseController {

  public function params(): array<BaseParam> {
    return [
      // user_id is optional and will be null if not provided
	  BaseParam::MongoIdType('user_id', ''),
	  BaseParam::StringType('first_name'),
	  BaseParam::StringType('last_name'),
	  BaseParam::StringType('phone'),
    ];
  }

  public function genFlow(): void {
    $this->saveUser();
    $this->retrieveUser();
  }

  public function saveUser(): void {
	$model = new AddressBookModel();
	$model->first_name = $this->param('first_name');
	$model->last_name = $this->param('last_name');
	$model->phone = $this->param('phone');

	AddressBookStore::save($model);
  }

  public function retrieveUser() {
    // If user_id is not null and is a valid MongoId
    if ($this->param('user_id')) {
      $user = AddressBookStore::findById($this->param('user_id');
    }
  }
}
```

### References

References are pointers to documents stored in a different collection than the one you specified in your model. Define a field of type `BaseRef<T>` in your model to specify a Reference.

Let's pick our `AddressBookModel` again:

```php
<?hh
class AddressBookModel extends BaseModel {
  const string COLLECTION = 'address_book';
  public string $first_name;
  public string $last_name;
  public string $phone;
  public BaseRef<DepartmentModel> $department;
}

class DeparmentModel extends BaseModel {
  const string COLLECTION = 'departments';
  public string $name;
}
```

We added a new field, `$department`, of type `DepartmentModel`. When you assign an object to `$department`, `BaseRef` will make sure that only a reference to the document will be saved.

```php
$department = new Department();
$department->name = 'GC&CS';

DepartmentStore::save($department);

$person = new AddressBookModel();
$person->first_name = 'Alan';
$person->last_name = 'Turing';
$person->department = $department->reference();

AddressBookStore::save($person);
```

Yes, you need to manually convert a model into a reference, but they will be unpacked into an object automatically.

```php
$person = AddressBookStore::findOne([
  'first_name' => 'Alan',
  'last_name' => 'Turing',
]);

echo $person->department->name; // GC&CS
```

### Aggregations

`BaseAggregation` pours syntactic sugar into your code by easing the number of brackets you will need to properly define an aggregation.

```php
$aggregation = new BaseAggregation();
    $aggregation
      ->match(['vendor_id' => ['$in' => ['abc2318', 'vlsj023', '230e98', '3eu109das']])
      ->unwind('contacts')
      ->group([
        '_id' => ['_id' => '$_id', 'type' => '$type', 'item' => '$item'],
        'email' => BaseAggregation::addToSet('contacts')])
      ->unwind('email')
      ->group([
        '_id' => ['item' => '$_id.item', 'email' => '$email'],
        'count' => BaseAggregation::sum(1)])
      ->group(['_id' => null, 'sum' => BaseAggregation::sum(1)]);

    $res = $contact_list_store->aggregate($aggregation);

    if (idx($res, 'ok')) {
       var_dump(idx($res, 'result')[0]['sum']);
    }

```