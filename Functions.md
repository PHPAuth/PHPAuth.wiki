## __construct
**Description**:  
> Creates link with database

**Parameters**:
> None    

**Returns**:  
> None  

## login
**Description**:  
> Logs a user in. Note: You need to take the returned session hash and create the auth_session cookie. The function does NOT do this.

**Parameters**:
> $username: string  
> $password: string : Length == 40 (Password must be twice hashed with sha1 client side)

**Returns**:  
> $return: array 


## register
**Description**:  
> Handles the registration of a new user.

**Parameters**:
> $email: string  
> $username: string  
> $password: string : Length == 40 (Password must be twice hashed with sha1 client side)

**Returns**:  
> $return: array


## activate
**Description**:  
> Activates an account by activation key after verifying it is not expired

**Parameters**:
> $activekey: string : Length == 20

**Returns**:  
> $return: array 

## requestReset
**Description**:  
> Creates a reset request for an email address and sends email

**Parameters**:
> $email: string

**Returns**:  
> $return: array 

## logout
**Description**:  
> Logs out the provided session

**Parameters**:
> $hash: string : Length == 32

**Returns**:  
> boolean

## getHash
**Description**:  
> Hashes string using multiple hashing methods for enhanced security

**Parameters**:
> $string : string : Length == 20

**Returns**:  
> $enc : string  : Length == 128

## getUserData
**Description**:  
> Gets user data for a given username and returns data as array

**Parameters**:
> $activekey: string : Length == 20

**Returns**:  
> $data: array 

## addNewSession
**Description**:  
> Creates a session for a specified UID

**Parameters**:
> $uid: integer

**Returns**:  
> $data: array 

## deleteExistingSessions
**Description**:  
> Removes all existing sessions for a given UID

**Parameters**:
> $uid: integer

**Returns**:  
> boolean

## deleteSession
**Description**:  
> Deletes a session from database based on session hash

**Parameters**:
> $hash: string

**Returns**:  
> boolean

## getUsername
**Description**:  
> Returns username based on session hash, useful for displaying on site

**Parameters**:
> $hash: string

**Returns**:  
> $username: string

## addNewLog
**Description**:  
> Adds data to log table

**Parameters**:
> $uid: integer  
> $action: string: Length < 100
> $info: string: Length < 1000

**Returns**:  
> boolean

## checkSession
**Description**:  
> Functio to check if a session is valid

**Parameters**:
> $hash: string: Length == 32  

**Returns**:  
> boolean

## updateSessionIp
**Description**:  
> Updates the IP of a session (used if IP has changed, but agent has remained unchanged)

**Parameters**:
> $sid: integer
> $ip: string

**Returns**:  
> boolean

## isEmailTaken
**Description**:  
> Checks if an email is already in use

**Parameters**:
> $email: string

**Returns**:  
> boolean

## isUsernameTaken
**Description**:  
> Checks if a username is already in use

**Parameters**:
> $username: string

**Returns**:  
> boolean

## addUser
**Description**:  
> Adds a new user to the database

**Parameters**:  
> $email: string
> $username: string  
> $password: string

**Returns**:  
> $uid: integer (The new user ID)

## addActivation
**Description**:  
> Creates an activation entry and sends email to user

**Parameters**:
> $uid: integer  
> $email: string

**Returns**:  
> boolean

## deleteUserActivations
**Description**:  
> Checks if a username is already in use

**Parameters**:
> $uid: integer

**Returns**:  
> boolean