## Welcome!

This package aims to provide a better Developer Experience (DX) to interact with various Cache Adapters required by a PHP Project. Powered by Symfony Cache, this library provides support for _**Stampede Prevention**_ out of the Box by opting to use Symfony _Cache Contracts_ instead of PSR-6 _Cache Interface_.

## Quick Setup

### Installation

```sh
composer require thewebsolver/cache
```

### Bootstrap

```php
use TheWebSolver\Codegarage\Lib\Cache\Cache;
use TheWebSolver\Codegarage\Lib\Cache\Factory;
use TheWebSolver\Codegarage\Lib\Cache\Data\PoolType;
use TheWebSolver\Codegarage\Lib\Cache\Data\Directory;

// If project has PSR-11 Container, then in the application bootstrap file,
// the container must auto-wire factory following the singleton pattern.
$container->singleton(Factory::class, fn(): Factory => new Factory());

// Then, initialize driver factory.
Factory::start($container);

/**
 * Registers default Cache Pool (as a Filesystem Adapter as an example).
 *
 * - Use one of the PoolType case as type.
 * - Use the respective DTO to pass configuration object.
 */
Cache::setDefaultPool(
	type: PoolType::FileSystem,
	config: new Directory(location: 'your/desired/cache/directory')
);

// Any other supported pool type registration to be used by application.
Cache::setDriver(
	type: PoolType::Database,
	config: new PdoDsn(dsn: 'mysql:host=localhost;port=3307;dbname=test')
);
```

### Usage

After bootstrap, use Cache Facade within application where applicable:

```php
// Using default Pool:
$item = Cache::add('cacheKey', 'cacheVale');

// ...

// Using any other registered Pool other than default:
$item = Cache::driver(PoolType::Database)->add('cacheKey', 'cacheValue');
```