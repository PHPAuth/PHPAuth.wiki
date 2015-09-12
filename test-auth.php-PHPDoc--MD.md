PHPAuth\Auth
===============






* Class name: Auth
* Namespace: PHPAuth





Properties
----------


### $dbh

    private mixed $dbh





* Visibility: **private**


### $config

    public mixed $config





* Visibility: **public**


### $lang

    public mixed $lang





* Visibility: **public**


Methods
-------


### __construct

    mixed PHPAuth\Auth::__construct(\PDO $dbh, $config, $lang)





* Visibility: **public**


#### Arguments
* $dbh **PDO**
* $config **mixed**
* $lang **mixed**



### login

    mixed PHPAuth\Auth::login($email, $password, $remember)





* Visibility: **public**


#### Arguments
* $email **mixed**
* $password **mixed**
* $remember **mixed**



### register

    mixed PHPAuth\Auth::register($email, $password, $repeatpassword, $params)





* Visibility: **public**


#### Arguments
* $email **mixed**
* $password **mixed**
* $repeatpassword **mixed**
* $params **mixed**



### activate

    mixed PHPAuth\Auth::activate($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### requestReset

    mixed PHPAuth\Auth::requestReset($email)





* Visibility: **public**


#### Arguments
* $email **mixed**



### logout

    mixed PHPAuth\Auth::logout($hash)





* Visibility: **public**


#### Arguments
* $hash **mixed**



### getSalt

    mixed PHPAuth\Auth::getSalt()





* Visibility: **public**




### getHash

    mixed PHPAuth\Auth::getHash($password)





* Visibility: **public**


#### Arguments
* $password **mixed**



### getUID

    mixed PHPAuth\Auth::getUID($email)





* Visibility: **public**


#### Arguments
* $email **mixed**



### addSession

    mixed PHPAuth\Auth::addSession($uid, $remember)





* Visibility: **private**


#### Arguments
* $uid **mixed**
* $remember **mixed**



### deleteExistingSessions

    mixed PHPAuth\Auth::deleteExistingSessions($uid)





* Visibility: **private**


#### Arguments
* $uid **mixed**



### deleteSession

    mixed PHPAuth\Auth::deleteSession($hash)





* Visibility: **private**


#### Arguments
* $hash **mixed**



### checkSession

    boolean PHPAuth\Auth::checkSession(string $hash)

Function to check if a session is valid



* Visibility: **public**


#### Arguments
* $hash **string**



### getSessionUID

    integer PHPAuth\Auth::getSessionUID(string $hash)

Retrieves the UID associated with a given session hash



* Visibility: **public**


#### Arguments
* $hash **string**



### isEmailTaken

    boolean PHPAuth\Auth::isEmailTaken(string $email)

Checks if an email is already in use



* Visibility: **private**


#### Arguments
* $email **string**



### addUser

    integer PHPAuth\Auth::addUser(string $email, string $password, $params)

Adds a new user to database



* Visibility: **private**


#### Arguments
* $email **string**
* $password **string**
* $params **mixed**



### getUser

    array PHPAuth\Auth::getUser(integer $uid)

Gets user data for a given UID and returns an array



* Visibility: **public**


#### Arguments
* $uid **integer**



### deleteUser

    array PHPAuth\Auth::deleteUser(integer $uid, string $password)

Allows a user to delete their account



* Visibility: **public**


#### Arguments
* $uid **integer**
* $password **string**



### addRequest

    boolean PHPAuth\Auth::addRequest(integer $uid, string $email, $type)

Creates an activation entry and sends email to user



* Visibility: **private**


#### Arguments
* $uid **integer**
* $email **string**
* $type **mixed**



### getRequest

    array PHPAuth\Auth::getRequest(string $key, string $type)

Returns request data if key is valid



* Visibility: **private**


#### Arguments
* $key **string**
* $type **string**



### deleteRequest

    boolean PHPAuth\Auth::deleteRequest(integer $id)

Deletes request from database



* Visibility: **private**


#### Arguments
* $id **integer**



### validatePassword

    array PHPAuth\Auth::validatePassword(string $password)

Verifies that a password is valid and respects security requirements



* Visibility: **private**


#### Arguments
* $password **string**



### validateEmail

    array PHPAuth\Auth::validateEmail(string $email)

Verifies that an email is valid



* Visibility: **private**


#### Arguments
* $email **string**



### resetPass

    array PHPAuth\Auth::resetPass(string $key, string $password, string $repeatpassword)

Allows a user to reset their password after requesting a reset key.



* Visibility: **public**


#### Arguments
* $key **string**
* $password **string**
* $repeatpassword **string**



### resendActivation

    array PHPAuth\Auth::resendActivation(string $email)

Recreates activation email for a given email and sends



* Visibility: **public**


#### Arguments
* $email **string**



### changePassword

    \PHPAuth\$return PHPAuth\Auth::changePassword(integer $uid, string $currpass, string $newpass, $repeatnewpass)

Changes a user's password



* Visibility: **public**


#### Arguments
* $uid **integer**
* $currpass **string**
* $newpass **string**
* $repeatnewpass **mixed**



### changeEmail

    array PHPAuth\Auth::changeEmail(integer $uid, string $email, string $password)

Changes a user's email



* Visibility: **public**


#### Arguments
* $uid **integer**
* $email **string**
* $password **string**



### isBlocked

    boolean PHPAuth\Auth::isBlocked()

Informs if a user is locked out



* Visibility: **private**




### addAttempt

    boolean PHPAuth\Auth::addAttempt()

Adds an attempt to database



* Visibility: **private**




### deleteAttempts

    boolean PHPAuth\Auth::deleteAttempts(string $ip)

Deletes all attempts for a given IP from database



* Visibility: **private**


#### Arguments
* $ip **string**



### getRandomKey

    string PHPAuth\Auth::getRandomKey(integer $length)

Returns a random string of a specified length



* Visibility: **public**


#### Arguments
* $length **integer**



### getIp

    string PHPAuth\Auth::getIp()

Returns IP address



* Visibility: **private**




### isLogged

    boolean PHPAuth\Auth::isLogged()

Returns is user logged in



* Visibility: **public**



