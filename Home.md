**Welcome to the phpcacher wiki!**  
  

***

**The PHP caching library**

**Note:**
This library is in continues development. `Redis` will be supported soon.

**Drivers currently supported**  
* Files  
* Apcu  

**Requirements**  
PHP 5.6 or greater

# What's new?
Added 4 custom methods for setting cache expiration.  
``` 
daily() - expires the cache on daily basis.  
hourly() - expires the cache every hour.  
everyThirtyMinutes() - expires the cache every 30minutes.  
everyFiveMinutes() - expires the cache every 5minutes.  

Example:  
Use the the Cacher in your class 
$cache = new Cacher;  
  
//set the driver, for apcu, replace parameter of `setDriver()` method with `apcu`  
$instance = $cache->setDriver('files');  

//prepare the data to store in the cache  
$data = array('id' => 1, 'name' => 'John Doe');  
  
//Store data to cache and expire every 5 minutes    
$instance->setKey('your_key')->setItem($data)->everyFiveMinutes();  
``` 
# Installation
Using composer  
Run this code in your cmd: `composer require crazymeeks/phpcacher dev-master`  
  
If this command fails, add this code to your `composer.json` under `require`  
`"crazymeeks/phpcacher": "dev-master"`  
Then run `composer update` and `composer dump-autoload --optimize` in your cmd/terminal  

# How to use ? 
Use the the Cacher in your class  
  
`use Crazymeeks\PHPCacher\Cacher;`

`$cache = new Cacher;`  
  
//set the driver, for apcu, replace parameter of `setDriver()` method with `apcu`  
`$instance = $cache->setDriver('files');`  

//prepare the data to store in the cache  
`$data = array('id' => 1, 'name' => 'John Doe');`  
  
**Store data to cache and set expiration. 3600=1hr**    
`$instance->setKey('your_key')->setItem($data)->expires(3600);`  
  
**Get Item in the cache**  
`$item = $instance->getItem('your_key');`  
  
**Setting custom cache directory**  
You can also set your own cache directory where the cache data will be save.  
`$instance->setDriver('files', '/tmp/');` // For windows users, `D:/cachetmp` or `C:/cachetmp`  

**Setting custom cache key**  
You can also set your custom cache key by adding second parameter to Cacher's setKey() method.  
This will help you ensure that your cache can't be claimed by other users.  
  
E.g `$instance->setKey('your_key', 'your_custom_key')->setItem($data)->expires(60);`  

**Deleting item from the cache**  
`$instance->deleteCache('you_key');`  
  
**Setting custom expiration**  
You can also set your custom expiration that will be use by the entire application  
Just call: `$instance->setExpiration(900);` // expires in 15minutes  
  
After this, you can pass 0 in the expires() method.  
  
Example: $instance->setKey('user')->setItem($data)->expires(0);  

**Purging the cache** 
  
You can purge the cache by calling  
`$instance->purgeAllCache();`  
This is usually useful after update & deletion of data  
  
**Report Bug**
Email: jeffclaud17@gmail.com