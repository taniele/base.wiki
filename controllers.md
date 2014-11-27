Controllers
===========

Controllers in Base can respond to multiple routes, but perform only one action.

Controllers inherit from `BaseController` or `BaseMutatorController`, and they are self-enforcing their lifecycle.

Lifecycle
=========
`ApiRunner` instantiates new controllers. Each time a new controllers is instantiated, the following happens:
- Parameters are parsed and filtered.
- The controller's `init()` method is called. This is where you run your controller's initialisation logic (i.e. you can't override `__construct()`)
- The controller's `genFlow()` method is called. This is where you tell your controller what it is going to do.
- If the controller runs with no errors, the controller will call `render()`. If you `invariant` at any point of the controller's execution, the controller will terminate its execution and will call `renderError()`. In both cases it expects that you return a `:base:layout`.

Controller Flow
===============
Use `genFlow()` to declare the methods that your controller will execute in order to render a successful response. `genFlow()` helps you write less boilerplate code to check if you reached a particular execution state. If any of the `genFlow()` methods fail, execution will stop.

Suppose that we have an `/example` endpoint, mapped to `ExampleController`.

```php
    <?hh
    class ExampleController extends BaseController {
      public ?DatabaseConnectionHandler $db = null;
      
	  public function genFlow(): void {
	    $this->connectToDatabase();
	    $this->saveDetails();
	  }

      protected function connectToDatabase(): void {
        $this->db = new DatabaseConnectionHandler();
        invariant($this->db, 'Cannot connect to database');
      }
      
      protected function saveDetails(): void {
        $record = [
          'first_name' => 'John',
          'last_name' => 'Doe',
        ];

        $result = $this->db->save($record);
        invariant($result !== false, 'Cannot save to database.');
      }

      public function render(): :base:layout {
        return
	      <base:layout>
		    <h1>Success!</h1>
	      </base:layout>;
      }

      public function renderError(InvariantException $e): :base:layout {
        return
          <base:layout>
            <h1>Error!</h1>
            <p>What happened?</p>
            <p>{$e->getMessage()}</p>
          </base:layout>;
      }
    }
```
Notice how we `invariant()`: we need to establish a connection to the database prior to saving a record. We `invariant()` if we cannot get a database connection, and we `invariant()` when we are not able to store our record.

When we `invariant()` (or, more generally, when we do not catch an `Exception`), the controller executes `renderError()` without terminating the execution of the other methods you listed in `genFlow()`.

So, for instance, we invariant at `connectToDatabase()`, your controller will not execute `saveDetails()` and it will fail gracefully to `renderError()`, where you can also trigger your recovery/rollback logic.

Mutators
========
Controllers inherit from `BaseController` (usually for `GET` requests) or from `BaseMutatorController` (usually for `POST`, `PUT`, `DELETE` requests).

Currently, Base does not enforce many rules against a `BaseMutatorController`, but in the future you can expect that:
- Only instances of `BaseMutatorControllers` can persist or mutate data (i.e. no write on `GET`)
- `BaseMutatorControllers` cannot render layouts (they can still return JSON responses).