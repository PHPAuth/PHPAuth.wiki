PHPAuth\Config
===============






* Class name: Config
* Namespace: PHPAuth





Properties
----------


### $dbh

    private mixed $dbh





* Visibility: **private**


### $config

    private mixed $config





* Visibility: **private**


### $config_table

    private mixed $config_table = 'config'





* Visibility: **private**


Methods
-------


### __construct

    mixed PHPAuth\Config::__construct(\PDO $dbh, string $config_table)

Config::__construct()



* Visibility: **public**


#### Arguments
* $dbh **PDO**
* $config_table **string**



### __get

    string PHPAuth\Config::__get(mixed $setting)

Config::__get()



* Visibility: **public**


#### Arguments
* $setting **mixed**



### __set

    boolean PHPAuth\Config::__set(mixed $setting, mixed $value)

Config::__set()



* Visibility: **public**


#### Arguments
* $setting **mixed**
* $value **mixed**



### setVerifyDefaults

    mixed PHPAuth\Config::setVerifyDefaults()

Danger foreseen is half avoided.

Set default verify* values.
REQUIRED FOR USERS THAT DOES NOT UPDATE THEIR `config` TABLES.

* Visibility: **private**



