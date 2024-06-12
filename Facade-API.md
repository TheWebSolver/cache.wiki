## Bootstrapping
These methods must be used in the project's bootstrap file. All other API calls will be based on data set by these setter methods.

**Features:**
- Two separate Cache Pool Type can be set by invoking it twice. Once for Cache Pool without encryption & again for Cache Pool with encryption.
- These methods return `true` if the driver is registered, `false` otherwise.
- Registered [Cache::driver()](#getting-driver) can be used accordingly based on whether [#3] parameter `$encrypted` value was passed as `true` or `false`:
	- If set to `false`, gets the Cache Pool Driver which stores cache value without encryption.
	- If set to `true`, gets the Cache Pool Driver which stores cache value by encrypting it. Keys are never encrypted and so it should never contain any sensitive information.

### Set Default Driver
```php
Cache::setDefaultPool(PoolType $type, object $config, bool $encrypted = false): bool;
```
Sets the default Cache Pool for the application request lifecycle. Once set, the given Pool Type will be used as the Cache Pool Driver to store cache. All [API](#apis) calls will route through this default driver (with non-encryption supported Cache Pool).

### Set Additional Drivers
```php
Cache::setDriver(PoolType $type, object $config, bool $encrypted = false): bool;
```
Sets additional Cache Pool drivers other than the default.

### Set encryption keys
```php
Cache::setEncryptionKeys(string|array $keys): bool;
```
Sets encryption keys for encrypting and decrypting the Cache Value. These must be set if either [default](#set-default-driver) or [additional](#set-additional-drivers) Cache Pool is registered with encryption support (_[#3] parameter `$encrypted` value was passed as `true`_). It is recommended to set them as environment variable or served from the Database based on the project structure.

**STEPS:**
- To generate encryption key, you can use PHP CLI like so:
```sh
php -r 'echo base64_encode(sodium_crypto_box_keypair());'
```
- Copy the generated output and store it in .env file or database as per the project setup.
    > The value is a `base64_encode`ed value. This library will decode the value for you.

    > Decoding the encrypted value happens lazily, meaning decoding only happens if encryption-enabled driver is being used.
- Finally, pass the encoded crypto value to the [above](#set-encryption-keys) bootstrap method like so:
    > The encryption keys and helper methods shown below are made-up names and just for example only.
```php
// Eg: from env file stored with key: "CACHE_DRIVER_ENCRYPTION_KEY" that can be retrieved using "env()" helper method.
Cache::setEncryptionKeys(keys: env('CACHE_DRIVER_ENCRYPTION_KEY'));

// Eg: from database with key: "cacheDriverEncryptionKey" that can be retrieved using "getOption" helper method.
Cache::setEncryptionKeys(keys: getOption('cacheDriverEncryptionKey'));

// Eg: if previously different encryption key was used, pass it so already encrypted cached value can be decrypted.
// From env file with previous key as: "CACHE_DRIVER_OLD_ENCRYPTION_KEY".
Cache::setEncryptionKeys(keys: array(
    env('CACHE_DRIVER_ENCRYPTION_KEY')     // New key that will be used from now on to encrypt/decrypt.
    env('CACHE_DRIVER_OLD_ENCRYPTION_KEY') // Will be used to decrypt previously encrypted cached value.
));
```

**NOTE:**
- Returns `true` if encryption keys registered successfully. Returns `false` on each subsequent calls to this method if keys are already registered.
 - If rotating encryption keys once in a while, all previous keys must be provided to decrypt the cached value. Once all cached items are removed, then those previous (old) encryption keys are no longer necessary and can safely be removed.
 - It is always recommended to use only one encryption key whenever possible to prevent cached value from being messed up as well as lose track of crypto keys rotation.

## Switching Drivers
This method helps switching from default driver to any other registered driver and use different Cache Pool other than the [default](#set-default-driver).

**Features:**
- By default, all registered drivers are Tag Aware drivers. Meaning cache Item supports tagging feature out of the box.
- Tag allows *_storing_* as well as *_invalidating/removing/deleting_* the cached value using the same tag that covers multiple cache items.

### Getting Driver
```php
Cache::driver(?PoolType $type = null, bool $basic = false, bool $encrypted = false): Driver;
```
Mix and match passed arguments to get one of the following:
- another registered driver, and/or
- basic driver without tagging feature, and/or
- driver that encrypts/decrypts Cache Item value. Only works if encrypted version of driver was bootstrapped using either [default](#set-default-driver) or [additional](#set-additional-drivers) method.

**Note:**
- Throws `LogicException` if this method is called to get driver with Pool Type that is not registered during application bootstrap.
- If `$type` is not passed, default Cache Pool is used and calling this method is useless unless:
	- [#2] parameter: `$basic = true` -> Get the Cache Pool Driver without tagging feature (not recommended).
        > `Cache::driver(basic: true)` will register the Basic Cache driver lazily, meaning the Basic driver for default or given Pool Type will only get registered the first time Basic driver is used.

        > It is by design that Basic Cache driver cannot be registered during bootstrap to discourage Basic Cache driver usage.
	- [#3] parameter: `$encrypted = true` ->  Get the Cache Pool Driver that supports value encryption.

### Getting Encrypted Driver

Alternative API to get the encrypted driver directly.
```php
Cache::encrypted(?PoolType $type = null, bool $basic = false): Driver;
```

## Validators
```php
Cache::isDefault(PoolType $type): bool;
```
Determines whether given pool type is set as default or not. To be a default Cache Pool Type, it must already be registered as a [default](#set-default-driver) driver.

```php
Cache::isSupported(PoolType $type): bool;
```
Determines whether given pool type is supported or not. To be a supported Cache Pool Type, it must already be registered as either [default](#set-default-driver) or [additional](#set-additional-drivers) driver.

## Getters
```php
$encoded = Cache::getDecryptionKeys(): array;
```
Gets the [encryption keys](#set-encryption-keys) used for decrypting cache value, if any. It will return registered `base64_encode`ed value as it is. To get the decoded crypto value, use below method.

```php
$decoded = Cache::decryptCryptoKeys();
```

Gets the decoded version of encryption keys used for decrypting cache value, if any. This is what Sodium Marshaller can actually use to decrypt the cached value.

## APIs

API calls are basically driver methods that will use the default _**tag-aware**_ _**non-encrypted**_ version of Cache Pool.
```php
// With tag-aware version for default Pool Type:
$taggableItem = Cache::driver()
	->tagged(tag: 'groupedByTag')
	->add(key: 'cacheKey', value: 'cacheValue');

// With encrypted version of Database Pool Type without tagging feature:
$encryptedBasicItem = Cache::encrypted(type: PoolType::Database, basic: true)
    ->add(key: 'cacheKey', value: 'cacheValue');

// Alternatively, longer form of above code:
$encryptedBasicItem = Cache::driver(type: PoolType::Database, basic: true, encrypted:true)
    ->add(key: 'cacheKey', value: 'cacheValue');
```

***
> All of the below methods can be used as shown in the example above.
***


```php
Cache::tagged(string|array $tag): Driver;

// Eg: Using "::tagged()" before "::add()" ensures the given tags are applied to the item being added.
Cache::tagged('tag1')->add(/* ...$args */);
```

Registers tags to be added to the new cache item. Only call this method if adding an item, otherwise it is useless.

```php
Cache::item(string $key): ?CacheItem;
```
Gets the item if it's value is cached to the Cache Pool, `null` if the given key does not have value stored in the Cache Pool.

```php
Cache::add(string $key, mixed $value, Time|DateTimeInterface|DateInterval|int|null $time = null): ?CacheItem;
```
Adds Cache Item value in the Cache Pool if it does not already exist. The return value will be:
- `CacheItem` -> If value is cached to the Cache Pool. The CacheItem object will be flashed for one time only.
- `null` -> On subsequent calls, the return type will be null as value has already been cached.

```php
Cache::addComputed(string $key, Closure $value, Time|DateTimeInterface|DateInterval|int|null $time = null): ?CacheItem;
```
Same as `Cache::add()` except value is a closure which will only be computed if Cache Pool does not have value. Using other methods has the same effect. It is just a wrapper method.

```php
Cache::until(DateTimeInterface $time, string $key, mixed $value): ?CacheItem;
```
Adds an item which expires at the given time.

```php
Cache::for(Time|DateInterval|int $time, string $key, mixed $value): ?CacheItem;
```
Adds an item which expires after given seconds or interval.

```php
Cache::persist(string $key, mixed $value): bool;
```
Returns `true` if item is cached indefinitely (until deleted manually), `false` otherwise.

```php
Cache::delete(string|array $key): bool;
```
Removes cached item(s) with given key(s).

```php
Cache::deleteExpired(): bool;
```
Removes cached items that have expired.

```php
deleteTagged(string|array $tags): bool;
```
Removes cached items that are tagged with the given value. Only works if `Cache::tagged()` is used.

```php
Cache::flush(): bool;
```
Removes all items inside the current Cache Pool.

```php
Cache::isTaggable(): bool;
```
Returns `true` if is a taggable cache pool, `false` otherwise.